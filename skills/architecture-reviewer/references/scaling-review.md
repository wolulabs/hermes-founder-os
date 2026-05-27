# Scaling Review

Do not optimize for scale before demand, but do identify obvious bottlenecks.

## Check

- Slow queries.
- Long-running jobs.
- Large file processing.
- Expensive AI calls.
- Rate-limited APIs.
- Real-time collaboration.
- Background processing needs.
- Observability gaps.

## Stage-Based Advice

MVP:

- Keep architecture simple.
- Add queues only for slow or failure-prone work.
- Cache only if a real bottleneck exists.

Growth:

- Add monitoring.
- Add job retries.
- Add indexes based on query patterns.
- Separate heavy workloads when justified.

## Output

List:

- Real scaling risks.
- Premature scaling work to defer.
- Simple mitigations.
- Monitoring needed.
