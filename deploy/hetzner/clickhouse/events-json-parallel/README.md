# Extra ClickHouse consumers for `clickhouse_events_json` (temporary)

Applied by hand on 2026-12-07 at 18:18 local time, during the drain of the Amplitude batch-import backlog
(see `ingestion-historical` in `../../docker-compose.pin.yml`).

PostHog's `kafka_events_json` reads the 12-partition `clickhouse_events_json` topic with a single
consumer (no `kafka_num_consumers`). With 11 `ingestion-historical` replicas it kept up with only ~300k
events/min, so the lag of group `group1` grew and live events were delayed too. ClickHouse 26.6
rejects `ALTER TABLE ... MODIFY SETTING` on Kafka tables, so instead of changing PostHog's own tables
this adds a parallel path into the same group and target:

- `par_kafka.sql` creates `kafka_events_json_par`: same topic and group `group1`, 3 consumers,
  each with its own thread.
- `par_mv.sql` creates `events_json_mv_par`: a byte-for-byte copy of `events_json_mv` that reads from
  the new table and writes to the same `writable_events`.

Result: 4 consumers × 3 partitions, `group1` lag back to ~100k, live events land within ~30 s.

**Remove after the import and re-import are done** (before any PostHog upgrade):

```bash
docker exec -i posthog-platform-clickhouse-1 clickhouse-client --database posthog < rollback.sql
```

These objects are not created by PostHog migrations, and a migration that rebuilds `events_json_mv`
will not know about them.
