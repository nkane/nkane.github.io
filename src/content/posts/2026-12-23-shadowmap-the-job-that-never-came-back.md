---
title: "ShadowMap: The Job That Never Came Back"
description: "A Postgres job queue that claims work with SKIP LOCKED is easy to get right until a worker dies holding a job. A lease-based reaper, a graceful hand-back on SIGTERM, and the heartbeat and fencing the lease turned out to need."
pubDate: 2026-12-23
tags: ["engineering", "go", "postgres", "shadowmap", "distributed-systems"]
---


# Scans that quietly stopped

If you've ever built a job queue on top of Postgres, it's easy to feel pretty good about it right up until the first
time a worker dies while holding a job.

ShadowMap runs all of its background work through a queue that lives in Postgres. A harvester process pulls passive
sources (DNS, certificate transparency, RDAP), a scanner process runs active scans, and both of them claim jobs from
the same `jobs` table. There's no Redis and no message broker. For a product this size I still think that's the right
call, since Postgres gives you most of what you need for free.

The bug showed up on staging. After some deploys, an org's active scan would just never finish. There was no error,
no dead-letter entry, and no retry. The job row sat there with `status = 'running'` and a `locked_at` from hours ago. The
worker that claimed it had been killed mid-scan by the deploy, and nothing was ever going to touch that row again.

# How a job gets claimed

The claim path is the standard Postgres queue pattern:

```sql
UPDATE jobs SET
	status = 'running',
	attempts = attempts + 1,
	locked_at = now(),
	locked_by = $1
WHERE id = (
	SELECT id FROM jobs
	WHERE status = 'queued' AND run_at <= now() AND kind = ANY($2)
	ORDER BY run_at
	FOR UPDATE SKIP LOCKED
	LIMIT 1
)
RETURNING id, kind, args, attempts, COALESCE(trace_context, '')
```

`FOR UPDATE SKIP LOCKED` lets any number of workers poll at once without blocking each other or double-claiming: each
one locks a different row, or skips past rows another transaction is holding. When the job finishes, the worker
marks it `succeeded`, or calls `Fail`, which either requeues it with exponential backoff or moves it to a terminal
`dead` state once `attempts` reaches `max_attempts`.

Look at the `WHERE` clause, though. It only claims `queued` rows. A row's lock in the SQL sense lasts as long as the
claiming transaction, which is milliseconds. After that, "this job is taken" is only recorded in the `status`
column. If the worker dies between the claim and the final status write, the row says `running` forever, and
`running` is a state nothing reads.

This is the failure mode of pretty much every queue built this way. Claiming a job is safe; however, releasing it
depends on the worker that claimed it staying alive long enough to do so.

# A reaper with a lease

The fix (#212) gives every claim a lease. A job that has been `running` for longer than the lease is assumed to
belong to a dead worker, and a reaper takes it back:

```sql
UPDATE jobs SET
	status      = CASE WHEN attempts >= max_attempts THEN 'dead' ELSE 'queued' END,
	last_error  = $2,
	locked_at   = NULL,
	locked_by   = NULL,
	run_at      = CASE WHEN attempts >= max_attempts THEN run_at ELSE now() END,
	finished_at = CASE WHEN attempts >= max_attempts THEN now() ELSE finished_at END
WHERE status = 'running' AND locked_at < now() - $1::interval
RETURNING status = 'dead'
```

A few decisions are packed into that statement.

**It's one statement.** The reaper doesn't select stale rows and then update them; it does both atomically. Two
harvester nodes running the reaper at the same time can't both requeue the same job, because the second `UPDATE`
re-checks `status = 'running'` after the first one commits and finds nothing to do. That makes it safe to run on
every node without leader election.

**It leaves `attempts` alone.** The claim already incremented it. If the reaper reset it, a job that crashes its
worker every time (a poison input, an OOM on one specific target) would be reaped and reclaimed forever. Leaving the
count as-is means it eventually hits `max_attempts` and lands in the same `dead` state as any other exhausted job,
where the dead-letter alerting already looks.

**It mirrors `Fail`.** Same `CASE` structure, same terminal state, same `finished_at` stamp. A reaped job and a
failed job look the same to everything downstream, except for the `last_error`, which says
`reaped: worker lease expired (stale running job)` so whoever reads the dead-letter list knows what happened.

The loop runs on the harvester, once a minute, and reaps every job kind, so a dead scanner's active scans come back
too. The lease defaults to 15 minutes via `SHADOWMAP_JOB_LEASE_TIMEOUT`, which is comfortably longer than any job I
expect to run.

# Handing work back on the way out

The reaper fixes the crash case, but most worker deaths on staging weren't crashes. They were deploys: the process
got SIGTERM, its context was cancelled, and it exited. With only the reaper, every deploy would strand whatever was
in flight for up to 15 minutes.

So workers also hand their jobs back on shutdown:

```go
func (q *Queue) ReleaseWorker(ctx context.Context, workerID string) (int, error) {
	tag, err := q.pool.Exec(ctx, `
		UPDATE jobs SET status='queued', locked_at=NULL, locked_by=NULL, run_at=now()
		WHERE status='running' AND locked_by=$1`, workerID)
	if err != nil {
		return 0, fmt.Errorf("queue: release worker: %w", err)
	}
	return int(tag.RowsAffected()), nil
}
```

It's scoped by `locked_by`, so one worker shutting down can't release jobs another worker is still running. And the
caller has to give it a fresh context:

```go
relCtx, cancel := context.WithTimeout(context.Background(), 5*time.Second)
w.Release(relCtx)
cancel()
```

This is a sneaky little trap in graceful shutdown code, and it's a really easy one to fall into. By
the time you're cleaning up, the context you've been passing around all along is the one that just got cancelled. Pass it to the database and the release fails immediately with
`context canceled`, which is exactly the "best effort" that never does anything. The 5-second timeout keeps a slow
database from holding up the exit.

The release is best-effort on purpose. If it fails, or the process is SIGKILLed before it runs, the reaper is still
there.

# What a lease without a heartbeat gets wrong

Writing this post, I went back through the worker code, and the lease had two gaps I didn't think about when it
shipped.

**A long job got reaped while it was still running.** The lease was measured from `locked_at`, which was set once at
claim time and never refreshed. There was no heartbeat. So "running for more than 15 minutes" and "owned by a dead
worker" were treated as the same thing. They aren't. An active scan against a large target that takes 20 minutes
would be requeued at minute 15, another worker would claim it, and now two workers are scanning the same target.

**The original worker's result still landed.** When that first worker finished, it wrote its outcome:

```go
`UPDATE jobs SET status='succeeded', finished_at=now(), last_error=NULL WHERE id=$1`
```

`WHERE id=$1`, and nothing else. It didn't check that it still held the job. So the worker that lost its lease could
mark a job `succeeded` while the second worker was halfway through it, or call `Fail` and requeue it for a third run.
The release had the `locked_by` check. The completion paths didn't.

There was a smaller version of the same thing at shutdown. The worker recorded each outcome with its run context, and
at shutdown that context is cancelled. So a job that finished in the last moment before exit failed to record
`succeeded`, stayed `running`, and `ReleaseWorker` put it back in the queue to run again. It had also already used an
attempt, which the release didn't refund, so a job interrupted by enough deploys in a row would dead-letter without
ever failing.

None of these were disasters for ShadowMap. Scans are mostly idempotent, the diff engine matches on identity so a
duplicate scan doesn't produce duplicate assets, and no job I know of runs for 15 minutes. But "no job I know of" was
holding a lot of weight there, so I fixed all of it (PR #287).

# Heartbeats, fencing and a refund

**A heartbeat.** While a job runs, the worker renews its lease every `lease / 3`, capped at a minute, so once a minute
with the default 15-minute lease. The renewal is fenced on the worker that holds the job:

```go
func (q *Queue) Heartbeat(ctx context.Context, j *Job) error {
	tag, err := q.pool.Exec(ctx, `
		UPDATE jobs SET locked_at = now()
		WHERE id = $1 AND status = 'running' AND locked_by = $2`, j.ID, j.LockedBy)
	if err != nil {
		return fmt.Errorf("queue: heartbeat: %w", err)
	}
	if tag.RowsAffected() == 0 {
		return ErrLeaseLost
	}
	return nil
}
```

Now the reaper's condition means "no sign of life for 15 minutes," which is what it was supposed to mean. The reaper
itself didn't change at all.

**Fenced completion.** `Succeed` and `Fail` take the whole job instead of an ID and add the same condition:

```go
UPDATE jobs SET status='succeeded', finished_at=now(), last_error=NULL,
	locked_at=NULL, locked_by=NULL
WHERE id=$1 AND status='running' AND locked_by=$2
```

A worker that lost its lease writes nothing and gets `ErrLeaseLost` back instead of silently overwriting someone
else's run. The heartbeat goroutine is also the first place a worker usually finds out. When a renewal comes back
`ErrLeaseLost`, it cancels the handler's context with that as the cause (`context.WithCancelCause`), so a worker that
lost its job stops working on it instead of finishing a scan whose result will be thrown away. A transient database
error on a heartbeat doesn't cancel anything; the next tick tries again, and the lease has room for a couple of
misses.

**Shutdown that records what finished.** Outcomes are now written on `context.WithoutCancel(ctx)` with a 5-second
timeout, the same trick as the release: cleanup gets its own context. A job that finishes during shutdown records
`succeeded`. A job whose handler errored *because* of the shutdown isn't marked failed; it's left for the release.

**A refund on release.** `ReleaseWorker` now hands the attempt back:

```sql
UPDATE jobs SET status='queued', locked_at=NULL, locked_by=NULL, run_at=now(),
	attempts=GREATEST(attempts - 1, 0)
WHERE status='running' AND locked_by=$1
```

A deploy isn't the job's fault, so it shouldn't count toward dead-lettering. The reaper still leaves `attempts` alone,
for the reason above: a job that keeps killing its worker should run out of retries.

The new database tests cover each piece: a heartbeat keeps a long job out of the reaper's reach, a stale worker can't
touch a job another worker reclaimed, a lost lease cancels the handler, a released job gets its attempt back, a job
interrupted by shutdown is left for the release, and a job that finishes during shutdown records success.

# Fin

This one was humbling in a good way. The first fix felt complete when it shipped, and it took writing this post for me
to notice that a lease without a heartbeat only measures how old a claim is, not whether the worker holding it is
still alive. It also took a while to see that fencing the claim side does nothing for a stale worker writing its
result on the way out.

If there is anything to take away from this, it's that the only record of a job being taken is a status value, so
something has to deal with the case where the worker never comes back. Do the reaping in a single atomic statement so
it's safe to run on every node, and don't reset retry counts when you recover a job, or a job that kills its worker
will be retried forever. Give your cleanup code its own context, because the one you have is the one that was just
cancelled. Fence every write a worker makes on a job, not just the claim. And when you hand work back during a
deploy, refund the attempt, since a deploy isn't the job's fault and shouldn't slowly dead-letter healthy work.
