# VT Data Platform

**Owner:** Triệu (Data Platform Engineer)
**Stack:** Apache NiFi, Kafka, StarRocks, Elasticsearch, Harbor registry; Dell Isilon storage
**Environments:** lab cluster → production

## Working constraint
No NIAM account yet. All work on VT systems is done after hours on a colleague's borrowed computer.

## Dec 2026 workstream
1. Hard-fix datetime on lab servers (System time mismatch error) — short-term workaround
2. NTP across lab cluster — proper time-sync fix
3. Harbor registry on lab → observe → then prod
4. Elasticsearch on prod
5. Migrate NiFi, Kafka, StarRocks (prod) to new Isilon zone
6. Monitoring & alerts for Isilon storage
7. Centralized logging for prod

## Open questions
- Monitoring / logging stack in use?
- Deadlines and priority order for the items above
- Who is the manager / who approves prod changes
