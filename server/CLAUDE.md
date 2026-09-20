# server/CLAUDE.md

- **Storage layer**: `server/storage.ts` exports a `DatabaseStorage` singleton (`storage`) implementing `IStorage`, but `IStorage` only covers `users` (get/getByUsername/insert). Routes for characters, saves, leaderboard, and analytics in `server/routes.ts` bypass that interface and query Drizzle directly via `storage.db.insert/select(...)` using the table schemas from `shared/schema.ts`. When adding a new persisted entity, either follow this direct-`storage.db` pattern or extend `IStorage` to keep it consistent with existing routes.
- **Sessions**: Express sessions are stored in-memory (`memorystore`), configured in `server/index.ts`. Production should use `connect-pg-simple` for persistent session storage.
