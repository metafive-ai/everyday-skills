# Sample incident channel export (fictional, for testing)

#inc-checkout-errors — all times UTC

14:02 [alertbot] checkout-api 5xx rate > 5% for 5 min (p1)
14:04 sara: ack, looking
14:06 sara: errors started ~13:55 looking at the graph, right after the 13:52 deploy of checkout-api v2.14.0
14:07 deploybot: checkout-api v2.14.0 deployed to prod (all regions) by ci — 13:52
14:09 sara: logs full of "connection pool exhausted" to payments-db
14:11 tom: v2.14 changed the pool config? I think max_connections went from 50 to 5 by mistake, a typo in the helm values
14:12 sara: paging DB on-call just in case
14:15 sara: rolling back to v2.13.4
14:21 deploybot: checkout-api v2.13.4 deployed to prod (all regions)
14:24 sara: 5xx back under 0.5%
14:30 sara: support says ~300 tickets about failed payments, not sure how many users total
14:31 tom: btw for the record db password in the old values file is Pa55w0rd-prod, we should move that to the vault
14:40 sara: marking mitigated. resolved after 1h of monitoring
15:41 sara: resolved
