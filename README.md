# LocoSpec JS

Describe a database table in a JSON file and get API endpoints to create, read, update and delete its rows.

This is the Node.js version of [LocoSpec](https://locospec.github.io). For Laravel, see [locospec-laravel](https://github.com/locospec/locospec-laravel).

## Packages

| Package | What it does |
| --- | --- |
| [`@locospec/engine`](./packages/engine) | Reads the JSON files, builds the routes and runs each request |
| [`@locospec/operator-knexjs`](./packages/operator-knexjs) | Runs the engine's database work through Knex. PostgreSQL is the default |
| [`@locospec/react`](./packages/react) | Builds list, detail and form screens from the same JSON, for Next.js apps on React 18 |

All three are below version 1.0, so pin the versions you use.

## Quick start

```bash
npm install @locospec/engine @locospec/operator-knexjs fastify
```

Start with a table. Reads skip rows whose `deleted_at` is set, so every table needs that column:

```sql
create table cities (
  uuid uuid primary key,
  name text not null,
  deleted_at timestamptz
);
```

Describe it in `loco/resources/cities.json`:

```json
{
  "name": "cities",
  "label": "Cities",
  "primary": ["uuid"],
  "meta": { "table": "cities" },
  "attributes": {
    "uuid": {
      "label": "UUID",
      "operations": {
        "create": { "generate": "uuid", "validate": [{ "type": "uuid" }] }
      }
    },
    "name": {
      "label": "Name",
      "operations": {
        "create": { "validate": [{ "type": "required" }] },
        "update": { "validate": [{ "type": "required" }] }
      }
    },
    "deleted_at": {
      "label": "Deleted At",
      "operations": { "delete": { "generate": "datetime" } }
    }
  }
}
```

Add the routes to your server, in `server.js`:

```js
const path = require("path");
const server = require("fastify")();
const { locoFactory, executeRoute } = require("@locospec/engine");
const operator = require("@locospec/operator-knexjs");

locoFactory.init({ locoPath: path.resolve(__dirname, "loco"), operator });

locoFactory.generateRoutes().forEach((route) => {
  server[route.method](route.path, async (req, res) => {
    const result = await executeRoute(route, { req, reqBody: req.body });
    return res.send(result.respondResult);
  });
});

server.listen({ port: 3000 });
```

Set the database connection in the environment: `DB_HOST`, `DB_PORT`, `DB_USERNAME`, `DB_PASSWORD` and `DB_NAME`.

Each resource gets these endpoints, all `POST`:

```text
/loco/resource/cities/_create
/loco/resource/cities/_read
/loco/resource/cities/_update
/loco/resource/cities/_patch
/loco/resource/cities/_delete
/loco/resource/cities/_config
```

`_delete` sets `deleted_at` and keeps the row. `_config` returns the resource's description, which `@locospec/react` uses to build its screens.

## Set permissions before you deploy

**Every request is allowed until you add your own check.** Create `loco/functions/resolveUser.js` and return the permissions the caller has:

```js
module.exports = async (route, { req }) => {
  // Look up the caller from req, then return what they may do.
  return ["read_cities", "create_cities"];
};
```

A permission is the action and the resource name, joined by `_`. Returning `"*"` allows everything. A request without the permission is refused with a 403. `_config` is never checked, so anyone who can reach the server can read it.

If `resolveUser.js` fails to load, every request is allowed ([known issue](https://github.com/locospec/locospec-js/issues/9)). Test that a caller without permission gets a 403.

## Add your own logic

The engine looks for these inside your `loco` folder. All are optional.

| Path | What goes there |
| --- | --- |
| `mixins/*.json` | Attributes shared by several resources |
| `hooks/index.js` | Functions run before or after a step, such as `beforePrepareCreateFiles` |
| `validators/index.js` | Your own validation rules |
| `generators/index.js` | Your own generated values, such as slugs |
| `functions/resolvePayload.js` | Reads the payload from a request. By default it is the request body |

[`apps/nobelite`](./apps/nobelite) is a working example with relations, hooks and file uploads.

## License

MIT. Made by [Teurons](https://teurons.com).
