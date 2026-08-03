This page is a record of manual executions run against each instance. Someday these sorts of things could go into an [async task runner](https://github.com/boom-astro/boom/issues/471), which would keep a log of everything, but for now, this is a way to make sure we know what manual mutations happened to the data and when.

## Caltech

| Date | Command run | Notes |
|------|-------------|-------|
| 2026-07-27 | `./enrich_reprocess ztf --config config.yaml --input-queue ZTF_alerts_enrichment_queue_reprocess` | Run exec'd into the ZTF scheduler Docker container in a tmux session. |

## UMN