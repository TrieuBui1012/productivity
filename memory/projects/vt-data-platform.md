# VT Data Platform

**Owner:** Triệu (Data Platform Engineer, infrastructure lead)
**Team:** DE lead heads Data Engineering; Triệu leads infrastructure
**Stack:** Apache NiFi, Kafka, StarRocks, Elasticsearch, Harbor registry; Dell Isilon storage
**Observability:** Prometheus + Grafana (metrics/alerts), ELK (logs)
**Environments:** lab cluster → production

## Working constraint
No NIAM account yet. All work on VT systems is done after hours on a colleague's borrowed computer.

## Dec 2026 workstream
1. Hard-fix datetime on lab servers (System time mismatch error) — short-term workaround
2. NTP across lab cluster — proper time-sync fix
3. Harbor registry on lab → observe → then prod
4. Elasticsearch on prod
5. Migrate NiFi, Kafka, StarRocks (prod) to new Isilon zone
6. Monitoring & alerts for Isilon storage — Prometheus + Grafana
7. Centralized logging for prod — ELK

## Open questions
- Deadlines and priority order for the items above
- NIAM ready date (Triệu will notify)
