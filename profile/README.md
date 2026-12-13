<div align="center">
  <a href="https://xansql.devnax.com">
    <img src="https://raw.githubusercontent.com/xansql/.github/main/profile/logo.png" alt="Xansql Logo" width="84" />
  </a>

  <h1>Xansql</h1>
  <p><strong>The full-stack, zero-codegen TypeScript SQL ORM for SQLite, MySQL, and PostgreSQL</strong></p>

  <p>
    <a href="https://xansql.devnax.com">Documentation</a>
    &nbsp;•&nbsp;
    <a href="https://www.npmjs.com/package/xansql">npm Package</a>
    &nbsp;•&nbsp;
    <a href="https://github.com/xansql/xansql/tree/main/examples">Framework Examples</a>
    &nbsp;•&nbsp;
    <a href="https://github.com/xansql/xansql/issues">Issues &amp; Feedback</a>
  </p>
</div>

---

### Why Xansql?

Xansql gives TypeScript teams one unified, schema-first ORM across backend servers and frontend apps—with zero code generation steps and batteries included:

| Capability | Highlights |
|---|---|
| **Zero-Codegen ORM & XQL** | Declarative schemas (`XQL.*`), type-safe relations (`one` / `many`), transactions (`AsyncLocalStorage`), `.transform()`, and lifecycle hooks |
| **Multi-Dialect & Scaling** | SQLite, MySQL, and PostgreSQL dialects; dynamic per-tenant sharding, read replicas with auto write sync, and `idleTimeout` cleanup |
| **Built-in Caching** | `Memory`, `File`, and `Redis` cache adapters with relation-aware tag invalidation and granular `db.purgeCache()` |
| **Encrypted Browser Bridge & Realtime** | Share one model definition across server and browser (`httpseal` RPC), chunked `XQL.file()` uploads, and SSE / WebSocket query buckets |
| **CLI, Faker Seeding & Studio** | `xql init`, `push`, `migrate` with rollback, `xql seed`, CSV/TSV/JSON/NDJSON/SQL `Model.export()`, and local **Xansql Studio** IDE |

---

### Quick Start

```bash
npm install xansql
npm install better-sqlite3   # or mysql2 / pg
```

```ts
import Xansql, { Model, XQL } from "xansql";
import SqliteDialect from "xansql/dialect/Sqlite";

class UserSchema extends Model {
  table = "users";
  schema = {
    id: XQL.id(),
    name: XQL.name(),
    email: XQL.email().unique(),
    password: XQL.password(true).transform(() => undefined),
    role: XQL.role(["admin", "editor", "viewer"] as const).default("viewer"),
    createdAt: XQL.createdAt(),
  };
}

const db = new Xansql({
  dialect: SqliteDialect("./app.sqlite"),
  cache: { ttl: 60_000 },
});

export const UserModel = db.model(UserSchema);

const admins = await UserModel.find({
  where: { role: "admin" },
  select: { id: true, name: true, email: true },
  cache: true,
});
```

Launch the built-in database IDE anytime:

```bash
npx xql studio
```

---

### Repositories & Ecosystem

| Repository | Description |
|---|---|
| [**`xansql/xansql`**](https://github.com/xansql/xansql) | Public hub with documentation, full-stack & backend [**examples**](https://github.com/xansql/xansql/tree/main/examples), release notes, and issue tracker |
| [**`xansql/website`**](https://github.com/xansql/website) | Official documentation site ([xansql.devnax.com](https://xansql.devnax.com)) |
| **Framework Integrations** | Ready-to-run examples for **Next.js**, **Xanix**, **React + Vite**, **Hono**, **Bun**, **Elysia**, **Express**, **Fastify**, **NestJS**, **SvelteKit**, **Nuxt 3**, **Remix**, and **Astro** |

---

<div align="center">
  Built by <a href="https://devnax.com">Devnax</a> • <a href="https://xansql.devnax.com/docs/introduction">Read the Docs</a>
</div>
