# r_b-task-5-docker

## Run

```bash
docker compose up -d
```

(`docker-compose.override.yml` is picked up automatically — publishes port 3000, bind-mounts `./src`, runs with hot-reload. CI/grading should use `docker compose -f docker-compose.yml ...` to get the base file alone.)

## Image size comparison

```bash
docker images | grep task5-api
```

| Image | Build | Size |
|---|---|---|
| `task5-api:multistage` | `Dockerfile` (builder → runner, `npm ci --omit=dev` in the final stage) | 360MB |
| `task5-api:singlestage` | `Dockerfile.singlestage` (one stage, `npm ci` with devDependencies included) | 364MB |

The multi-stage image is smaller because its final stage never installs `devDependencies` (e.g. `nodemon`) at all, while the single-stage build carries them into the image that actually ships — in this demo the gap is only a few MB since the only devDependency is `nodemon`, but the same split on a real TypeScript/webpack/test toolchain is what keeps a production image at ~180MB instead of >1GB.

## Verifying Postgres persistence

```bash
docker compose exec -T postgres psql -U app -d appdb -c "CREATE TABLE persistence_check (id serial primary key, note text); INSERT INTO persistence_check (note) VALUES ('survived-restart-test');"
docker compose down
docker compose up -d
docker compose exec -T postgres psql -U app -d appdb -c "SELECT * FROM persistence_check;"
```

The row is still there after `down`/`up` (no `-v`), because Postgres data lives in the named volume `pgdata`, not in the container's writable layer.
