---
name: blog-post
description: >
  Write, revise, schedule or publish a post for Nick's blog (nkane.github.io, Astro) in his voice from the 8-bit
  breadboard computer post. Use whenever drafting a new post, filling schedule gaps, updating a post after a fix
  lands, or doing a voice pass. Covers voice, honesty rules, front matter, the preview build, and the one-PR-per-post
  workflow.
---

# blog-post

Posts on this blog are engineering write-ups about Nick's projects (chippy, nessy, ShadowMap and others), in Nick's
own voice. Every post has to pass three bars: it sounds like him, every claim in it is true, and it renders.

## 1. Voice

The reference is `src/content/posts/2024-08-23-8-bit-breadboard-computer.md`. Read its opening and its `## Fin`
section before writing. The voice is:

- **First person and conversational.** It reads like Nick talking someone through what happened. Contractions are
  fine. So are "So, here I am", "Fast forward", "needless to say" and "To be clear".
- **Open with why it mattered.** Start with a short personal setup (what bugged him, why he cared, what he was
  trying to do), then the system. Don't open with a dry description of the architecture.
- **Use asides and light humor.** For example, "talk about being thrown in to the deep end of the pool filled with
  sharks and carrying a baby." A censored "s%!t" or "f#%k" is in character, but rarely: at most one per post, and
  not in every post.
- **Write in sentences that flow.** He links clauses with "; however," and "so". Avoid the terse, aphoristic
  one-liners that sound like a slide deck, like "The claim is safe. The release isn't." Write it as a sentence a
  person would say instead.
- **Be honest about struggle and surprise,** but only when it describes something that really happened in the work
  (a bug found while writing, a release that went sideways).
- **Vary your reactions; don't repeat stock phrases.** Readers notice when every post "bugged me", was "pretty
  happy", "stung a little" or had "an oh no moment". Write the reaction that fits this moment in this post. Use a
  reaction phrase at most once per post, and before merging grep the other posts for it
  (`grep -il "PHRASE" src/content/posts/*.md | wc -l`); if more than two other posts already use it, rephrase.
- **End with `# Fin`.** The closing is a prose section, never a bold-bullet "Takeaways" list. Write one paragraph of
  reflection on what stuck, then one that starts "If there is anything to take away from this, it's ..." and walks
  through the lessons in sentences.

Technical sections stay plainly explanatory, the way the reference post explains the clock module or the ALU. The
voice lives in the framing, the transitions and the close. It shouldn't turn the technical content into jokes.

### Never invent his history

Don't make up experiences, opinions about his past, hobbies or anecdotes, such as "I've sat through enough vendor
demos" or "the first time I built one of these". Only use:

- what he has written in earlier posts, such as building Ben Eater's 8-bit breadboard computer (LEDs and a hex
  display, a kit bought for his birthday in November 2020, finished August 2024);
- what happened in the work itself (PRs, issues, bugs found while writing);
- framing that makes no claim about his past ("it's easy to feel good about this until ...").

If an opening needs a personal hook you can't back up, ask him or use neutral framing.

## 2. Honesty rules

- **Read the code before you describe it.** Quote real code from the repo or a merged PR, trimmed but not
  rewritten. Check every number, flag name, default and file path against the source.
- **Check the reasons, not just the facts.** If a PR says "to avoid an import cycle", check that the cycle exists
  (`go list -deps`). If it doesn't, the post says so.
- **Write a gap section when there is a gap.** Walking the code end to end for a post often finds problems. Say what
  is still wrong, plainly, with how it fails. Don't hide it or soften it.
- **Track the gap with an issue.** File it in the project's repo (Goal / Acceptance) and cite the number. In
  ShadowMap, file issues and don't edit code from a blog session unless Nick asks for it.
- **After a fix lands,** update the post: put the gap section in the past tense, add a section on the fix quoting
  the merged code with its PR number, and update the description.
- **Don't overclaim tests.** Say what was run, what failed on the old code, and what wasn't checked (for example,
  "not visually verified").

## 3. Format

- **Path:** `src/content/posts/YYYY-MM-DD-slug.md`. The slug drops dots (`v1.3` becomes `v13`).
- **Front matter:**

  ```yaml
  ---
  title: "Project: Title in Title Case"
  description: "One or two sentences on what the post covers, including the gap or fix."
  pubDate: YYYY-MM-DD
  tags: ["engineering", "<project>", "<language>", ...]
  ---
  ```

  Optional fields: `updatedDate`, `draft: true`.
- **Headings:** `#` for sections inside the body. Don't put an H1 title in the body; the layout renders it.
- **No em dashes in prose.** Use commas, colons, semicolons or parentheses. Em dashes inside quoted code are fine.
- **Links:**
  - Internal links are `/posts/<slug>/`.
  - A live post must never link to a future-dated post, because that link 404s until the date.
  - chippy and nessy are public: link their PRs and issues, e.g. `[chippy#549](https://github.com/nkane/chippy/pull/549)`.
  - **ShadowMap is private:** refer to its numbers as plain text (`PR #296`, `#319`) and never link the repo.
- **Length:** usually 1,300 to 2,300 words.

## 4. Schedule

- Future-dated posts are hidden by `isPublished` in `src/utils/posts.ts` until their `pubDate`, so posts can be
  merged ahead of time.
- To find gaps, list `src/content/posts/` from today onward and look for missing dates. When asked for a release
  schedule, give a table of date, project and title.
- Alternate projects where you can, and avoid three posts in a row on the same topic.

## 5. Workflow

1. **Research.** Read the PRs, issues and code. ShadowMap is at `~/dev/nkane/ShadowMap` (private) and chippy at
   `~/dev/nkane/6502/chippy`. Read only; don't touch uncommitted work in those checkouts.
2. **Draft** the post in the voice above.
3. **Check the draft:**
   - Search the prose for em dashes.
   - Search for `# Takeaways`. There should be none; the close is `# Fin`.
   - Make sure there's a body after the front matter, not just front matter.
4. **Preview build with future posts visible.** Back up `posts.ts` to the scratchpad, make `isPublished` return true,
   build, then restore it:

   ```bash
   S=<scratchpad>
   cp src/utils/posts.ts $S/posts.ts.bak
   sed -i '' 's/return post.data.pubDate.valueOf() <= now.valueOf();/return true;/' src/utils/posts.ts
   npm run build; cp $S/posts.ts.bak src/utils/posts.ts
   ```

   Then check that `dist/posts/<slug>/index.html` exists and has the body, and that internal links resolve in
   `dist/`. Finish with a normal `npm run build` and confirm `git status` doesn't show `posts.ts`.
5. **One PR per post.**
   - Branch `post/<slug>` from `master`.
   - The commit subject is `post: <title or short change>`.
   - The PR body says what the post covers and that the preview build rendered it. Use the attribution lines the
     session gives you.
   - Confirm the PR changes exactly one file, then `gh pr merge <n> --squash --delete-branch`. Blog PRs have no CI.
6. **Pull master** afterwards and run the normal build once more.

### Shell gotchas (zsh)

- A space-separated list in a variable does not word-split in zsh. Loop with `while read p; do ...; done < list`,
  not `for p in $files`.
- Copy edited files to the scratchpad and check the copies exist **before** any `git checkout --` or
  `git stash`. A failed copy followed by a checkout throws the work away.
- `rm` is aliased; use `command rm -f`.

## 6. Final checklist

- [ ] Opens with a personal "why", ends with a prose `# Fin` section.
- [ ] No invented history. Every personal detail is from his posts or from the work.
- [ ] No stock reaction phrase reused from other posts ("bugged me", "pretty happy", "stung a little", ...).
- [ ] Every code block, number and reason was checked against the source.
- [ ] Gaps are stated, with issue numbers.
- [ ] No em dashes in prose, no links from live posts to future posts, no ShadowMap links.
- [ ] The preview build renders the body, the normal build is clean, and `posts.ts` is restored.
- [ ] One PR per post, one file each, squash-merged.
