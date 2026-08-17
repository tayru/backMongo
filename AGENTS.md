# backmongo

Small Express + Mongoose CRUD REST API for blog "Posts". Single service, no frontend, no monorepo.

## Cursor Cloud specific instructions

### Services
- **Express API** — `npm start` (runs `nodemon index.js`). Listens on **port 5000** (hardcoded in `index.js`). Routes under `/api/posts` (POST, GET all, GET `/:id`, PUT, DELETE).
- **MongoDB** — required dependency. Connection is hardcoded to `mongodb://localhost:27017` in `index.js`.

### Non-obvious caveats
- MongoDB is installed at the system level (`mongodb-org` 8.0) but is **NOT** started by the update script. Start it yourself before running the API, e.g.:
  `mongod --dbpath /var/lib/mongodb --logpath /var/log/mongodb/mongod.log --port 27017`
  (systemd is not reliable in this container; run `mongod` directly, backgrounded via tmux.)
- `mongoose.connect()` runs **before** `app.listen()`, so the API will silently fail to start (only logs the error) if MongoDB is unreachable. Always confirm Mongo is up first (`mongosh --eval 'db.runCommand({ping:1})'`).
- Port `5000` and the DB URL are **hardcoded** — no `.env` / config; nothing to configure.
- `fileService.js` writes uploads to a `static/` dir that is not auto-created and not wired into the active controller path; not needed for basic CRUD.

### Tests / Lint
- **No test suite** and **no lint config** exist. `npm test` fails with the default npm error. Verify changes by hitting the API with `curl` against a running server + Mongo.
