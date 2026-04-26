# Memory Index (tier 1)

- [Auth Provider](auth_provider.md) — We use Clerk; never roll our own
- [DB Migration Workflow](db_migration_workflow.md) — Two-phase deploys for non-null columns
- [Feature Flag Convention](feature_flag_convention.md) — Flags live in config/flags.exs; remove within 2 weeks of full rollout
- [Tests Hit Real DB](tests_real_db.md) — Integration tests must hit real Postgres, not mocks
- [Oncall Dashboard](oncall_dashboard.md) — grafana.internal/d/api-latency is the page-on-red dashboard
