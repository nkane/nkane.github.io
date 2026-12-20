---
title: "ShadowMap: The Job That Never Came Back"
description: "A Postgres job queue that claims work with SKIP LOCKED is easy to get right until a worker dies holding a job. A lease-based reaper, a graceful hand-back on SIGTERM, and the two things a lease without a heartbeat still gets wrong."
pubDate: 2026-12-23
tags: ["engineering", "go", "postgres", "shadowmap", "distributed-systems"]
---


# Scans that quietly stopped

ShadowMap runs its background work through a job queue that lives in Postgres: a harvester process pulls passive
sources (DNS, certificate transparency, RDAP), a scanner process runs active scans, and both claim jobs from the same
`jobs` table. No Redis, no broker. For a product this size that's the right call, and Postgres gives you most of
what you need for free.

The bug showed up on staging. After some deploys, an org's active scan would just never finish. No error, no
dead-letter entry, no retry. The job row sat there with `status = 'running'` and a `locked_at` from hours ago. The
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

That's the failure mode of every queue built this way. The claim is safe. The release depends on the claimer staying
alive.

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

That's the small trap in graceful shutdown code. By the time you're cleaning up, the context you've been using all
along is the one that was just cancelled. Pass it to the database and the release fails immediately with
`context canceled`, which is exactly the "best effort" that never does anything. The 5-second timeout keeps a slow
database from holding up the exit.

The release is best-effort on purpose. If it fails, or the process is SIGKILLed before it runs, the reaper is still
there.

# What a lease without a heartbeat gets wrong

Writing this post, I went back through the worker code, and the lease has two gaps I didn't think about when it
shipped.

**A long job gets reaped while it's still running.** The lease is measured from `locked_at`, which is set once at
claim time and never refreshed. There's no heartbeat. So "running for more than 15 minutes" and "owned by a dead
worker" are treated as the same thing. They aren't. An active scan against a large target that takes 20 minutes gets
requeued at minute 15, another worker claims it, and now two workers are scanning the same target.

**The original worker's result still lands.** When that first worker finishes, it writes its outcome:

```go
`UPDATE jobs SET status='succeeded', finished_at=now(), last_error=NULL WHERE id=$1`
```

`WHERE id=$1`, and nothing else. It doesn't check that it still holds the job. So the worker that lost its lease can
mark a job `succeeded` while the second worker is halfway through it, or call `Fail` and requeue it for a third run.
The release has the `locked_by` check. The completion paths don't.

There's a smaller version of the same thing at shutdown. The worker records each outcome with its run context, and
at shutdown that context is cancelled. So a job that finishes in the last moment before exit fails to record
`succeeded`, stays `running`, and `ReleaseWorker` puts it back in the queue to run again. It also already used an
attempt, which the release doesn't refund, so a job that's interrupted by enough deploys in a row dead-letters
without ever failing.

None of these are disasters for ShadowMap today. Scans are mostly idempotent, the diff engine matches on identity so a
duplicate scan doesn't produce duplicate assets, and no job I know of runs for 15 minutes. But "no job I know of" is
holding a lot of weight there.

The fixes are well known:

- **A heartbeat.** The worker bumps `locked_at` every minute or so while the job runs. Then the lease means "no sign
  of life for 15 minutes," which is what it was supposed to mean.
- **Fenced completion.** `Succeed` and `Fail` add `AND status = 'running' AND locked_by = $worker`. A worker that
  lost its lease writes nothing, and can tell from `RowsAffected` that it lost it.

Both are in the backlog.

# Takeaways

- **A claim column is a promise to come back.** If the only record that a job is taken is a status value, something
  has to handle the case where the claimer never returns.
- **Do the reaping in one statement.** Atomic `UPDATE ... WHERE` with the condition re-checked is what makes it safe
  on every node.
- **Don't reset retry counts on recovery.** Otherwise a job that kills its worker is retried forever.
- **Cleanup code needs its own context.** The one you have is the one that was just cancelled.
- **A lease without a heartbeat measures age, not liveness.** And a lease without fencing on the write side only
  stops new claims, not stale results.
