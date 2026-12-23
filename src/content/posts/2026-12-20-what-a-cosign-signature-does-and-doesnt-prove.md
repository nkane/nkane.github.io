---
title: "What a Cosign Signature Does and Doesn't Prove"
description: "Every nessy release artifact ships with a keyless cosign bundle and an SPDX SBOM. Here is exactly what verifying one of those bundles tells you, what it can't, and where build provenance attestations fill the gap."
pubDate: 2026-12-20
tags: ["engineering", "security", "supply-chain", "sigstore", "nessy"]
---


# A `.cosign.bundle` next to every download

It's really easy to see a green "Verified OK" and stop thinking, so I wanted to dig into what that line actually buys
you. Every [nessy](https://github.com/nkane/nessy) release ships each archive, each `.deb` / `.rpm` / `.apk`, and
`checksums.txt` with a matching `.cosign.bundle`, plus an SPDX SBOM per archive. The README has a one-command recipe
for checking a download:

```sh
cosign verify-blob \
  --certificate-identity=https://github.com/nkane/nessy/.github/workflows/release.yml@refs/tags/<TAG> \
  --certificate-oidc-issuer=https://token.actions.githubusercontent.com \
  --bundle nessy_<VERSION>_linux_x86_64.tar.gz.cosign.bundle \
  nessy_<VERSION>_linux_x86_64.tar.gz
```

When I set this up ([ADR 0009](https://github.com/nkane/nessy/blob/main/docs/adr/0009-v1.0.0.md)), the smoke test
was a `v0.9.0-rc.1` prerelease and the line that mattered was `Verified OK`. I wanted to know exactly what that line
means, because "signed" gets read as "safe" a lot more often than it should.

# What's in the bundle

nessy signs **keyless**. There's no long-lived private key in a repository secret. The release job asks GitHub
Actions for an OIDC token (that's the `id-token: write` permission), and for each file:

```sh
cosign sign-blob --yes --bundle "${f}.cosign.bundle" "${f}"
```

So what does that actually do? Under the hood, cosign:

1. Generates a throwaway key pair in memory.
2. Sends the public key and the OIDC token to **Fulcio**, Sigstore's certificate authority. Fulcio checks the token
   and issues a certificate, valid for about ten minutes, that binds the public key to the identity in the token.
   For a GitHub Actions run, that identity is the workflow file and ref:
   `https://github.com/nkane/nessy/.github/workflows/release.yml@refs/tags/v1.0.0`.
3. Signs the file's SHA-256 digest with the throwaway key.
4. Records the signature and certificate in **Rekor**, Sigstore's public append-only transparency log, which
   returns a signed timestamp and an inclusion proof.
5. Writes certificate, signature and Rekor proof into the bundle, and throws the private key away.

Verification reverses it: check the certificate chains to Fulcio's root, check the signature over the file's digest,
check the Rekor proof shows the signature was logged while the ten-minute certificate was still valid, and check the
identity in the certificate matches the `--certificate-identity` and `--certificate-oidc-issuer` you passed.

That last check is the one that's easy to skip, and it matters the most. Without those two flags you've only proven that *someone* with *some* identity
signed the file. Anyone can get a Fulcio certificate for their own GitHub workflow.

# What `Verified OK` proves

With the identity flags set, a successful verify tells you three things:

- **Integrity.** The bytes on your disk are the bytes that were signed. One flipped bit fails the check.
- **Signer identity.** The signature came from a run of `.github/workflows/release.yml` in `nkane/nessy`,
  triggered on that tag ref, with GitHub as the token issuer. Not from my laptop, not from a fork, not from a
  different workflow in the same repo.
- **When.** Rekor's timestamp puts the signing inside the certificate's validity window, and the log entry is
  public, so a signature made with a stolen token would be visible to anyone watching the log.

That's a meaningful amount, to be clear. It rules out a swapped file on the releases page, a tampered mirror, and a release
signed by anything other than the release workflow.

# What it doesn't prove

**It doesn't prove which commit was built.** The identity says `@refs/tags/v1.0.0`, and git tags can be moved. The
Fulcio certificate does carry the commit SHA as an extension, and cosign can check it
(`--certificate-github-workflow-sha`), but the recipe in the README doesn't ask for it, so as written it trusts the
tag.

**It doesn't prove the build was clean.** The signature covers whatever the workflow produced. nessy's release is
hand-rolled (an Ebiten CGO app can't cross-compile from one runner): five native build jobs upload archives, and a
separate finalize job downloads them, checksums, signs and publishes. Everything those jobs ran is trusted
implicitly: the `actions/*` steps pinned by major tag, `sigstore/cosign-installer@v3`, the Go toolchain, the Ebiten
dev libraries from apt, and nfpm, which comes from a goreleaser apt repo added with `[trusted=yes]`. If any of those
were compromised, the output would be malicious and **correctly signed**. A signature records who signed, not what
went into the build.

**It doesn't prove the code is any good.** Bugs get signed just as reliably as fixes, sadly.

**It isn't Apple code signing.** On macOS, Gatekeeper knows nothing about Sigstore. The binary is cosign-signed but
not notarized, so the Homebrew cask clears the quarantine attribute after install. That's a convenience, and it
means Gatekeeper has no say at all. The cosign bundle is the only check there is, and only if you run it.

# Two gaps I found writing this

It took going through the workflow line by line for this post for me to notice two things the README's "every artifact is signed"
glosses over.

**The SBOMs aren't signed.** The signing step loops over `nessy_*` and `checksums.txt`, and it runs *before* the step
that generates the SBOMs. So the `.spdx.sbom.json` files ship with no bundle, and they aren't in `checksums.txt`
either. An SBOM you can't verify is an unsigned claim about what's inside a signed file. The fix is to move SBOM
generation ahead of checksums and signing, or better, attach the SBOM as a signed attestation rather than a loose
file.

**Package managers don't check any of it.** The Homebrew cask pins SHA-256 hashes, which the same workflow computes
from the same archives, so it protects against a swapped download but trusts the release itself. The AUR
`PKGBUILD` uses `sha256sums=('SKIP')`, so it checks nothing at all. Most people install through one of those two,
not by running `cosign verify-blob`. The AUR one is an easy fix: emit the real hash, the way the cask does.

# Where provenance fills the gap

The missing piece in "who signed it" is "what was built, from what, and how." That's what a **build provenance
attestation** records. GitHub's `actions/attest-build-provenance` produces a signed
[SLSA](https://slsa.dev/) provenance statement for each artifact, covering the repository, the **exact commit
SHA**, the workflow and the event that triggered it, and the runner. It's signed with the same Sigstore machinery, so
it inherits the integrity and identity guarantees above, and it's verified with one command:

```sh
gh attestation verify nessy_1.0.0_linux_x86_64.tar.gz --repo nkane/nessy
```

That closes the "which commit" gap without anyone having to remember the extra cosign flag, and it turns the build
from "a release workflow signed this" into "this commit, built by this workflow, on a GitHub-hosted runner, produced
these exact bytes."

It still doesn't make the build trustworthy, though. A compromised action in the build job would end up in an accurately
described build. What provenance gives you is an **auditable** build: when something goes wrong, you can trace an
artifact back to a commit and a run, and you can write policy against it, like "only accept artifacts built from
`main` by `release.yml`." Getting further, to a build that's isolated from the workflow that triggers it, means
moving to a reusable builder workflow, and nessy isn't there yet.

# What I'm changing

- Add `--certificate-github-workflow-sha` to the README's verify recipe, or replace the recipe with
  `gh attestation verify` once provenance is in place.
- Generate SBOMs before checksums and signing, so they're covered.
- Add `actions/attest-build-provenance` to the finalize job for every artifact.
- Stop the AUR package from skipping its checksum.

None of these is a big change.

# Fin

Walking the release workflow for this post showed me how much of the trust story sits outside that one
`Verified OK` line.

If there is anything to take away from this, it's to know exactly what `Verified OK` covers. It's a strong claim about
who produced the bytes, and it says nothing about whether the build that produced them can be trusted. Always pass the
identity flags, since without them you've only proven that someone signed the file. Make sure everything you ship is
actually inside the signing step, SBOMs included, and remember that most people install through a package manager, so
that's where the checks have to hold. Provenance gets you from "who signed it" to "what was built, from what," which
makes the build auditable, even if it doesn't make it trustworthy.
