# Gestur

Gestur is a self-hosted gesture-drawing practice app. Point it at a folder of
reference images and it will run timed drawing sessions (e.g. 10x 1-minute
poses), let you browse and tag your image library, and track your practice
stats and streaks over time.

- **Timed drawing sessions** — pick an image count, duration, and optional
  filters (directories, subjects, fields), then draw against a randomized
  slideshow.
- **Library browsing & tagging** — browse your image folders, assign subjects
  and fields to images, and manage them in bulk.
- **Stats & streaks** — track session history and daily practice streaks.
- **Multi-user with roles** — an `admin` role manages users and library data;
  a `user` role can draw, tag, and view their own stats.

All image and session data stays on your own machine/server — there's no
external service involved.

## How it works

Gestur reads images from a directory you provide (`IMAGE_DIR`) and stores its
database and other application data in a separate directory (`DATA_DIR`). It
never writes to your image directory, so it's safe to mount it read-only.

## Self-hosting with Docker Compose (recommended)

This is the quickest way to run Gestur in production.

1. Create a working directory and a `compose.yaml` file:

   ```yaml
   services:
     gestur:
       image: ghcr.io/sam-leishman/gestur:latest
       # Or build from source instead of using a published image:
       # build:
       #   context: https://github.com/sam-leishman/gestur.git
       # Uncomment and set to the UID:GID that owns the host directories below
       # if the container's default user can't write to them (see "File
       # permissions" below — common on NAS devices like Synology/Unraid).
       # user: "1000:1000"
       ports:
         - "3000:3000"
       environment:
         NODE_ENV: production
         # Comma-separated list of extra hosts/origins allowed to serve the app,
         # e.g. a LAN IP and/or a domain behind a reverse proxy. localhost is
         # always allowed.
         # AUTH_ALLOWED_HOSTS: "http://192.168.1.50:3000,https://gestur.example.com"
         # Optional: require a token on the first-run admin setup page.
         # SETUP_TOKEN: "change-me"
       volumes:
         # Your reference images, mounted read-only.
         - ./images:/images:ro
         # Database, auth secret, and generated thumbnail cache.
         - ./data:/data
       restart: unless-stopped
   ```

2. Create the `images` directory and add your reference images to it
   (subfolders are supported and can be used as filters):

   ```sh
   mkdir -p images data
   # copy/symlink your images into ./images
   ```

3. Start the app:

   ```sh
   docker compose up -d
   ```

4. Visit `http://localhost:3000`. Since no users exist yet, you'll be taken
   to `/setup` to create the first admin account.

### Building the image yourself

If you'd rather build locally instead of pulling a published image, clone the
repo and point `build.context` at it, or build and tag it manually:

```sh
git clone https://github.com/sam-leishman/gestur.git
cd gestur
docker build -t gestur .
```

Then reference `image: gestur` in `compose.yaml` instead of `build`.

### File permissions

The container runs as the non-root `node` user (UID 1000 by default) and
needs write access to `DATA_DIR` (for the database, auth secret, and
thumbnail cache). If you bind-mount a host directory owned by a different
UID/GID — common on NAS devices like Synology or Unraid, where your user's
UID is often something other than 1000 — the container won't be able to
write to it and will fail to start or persist data.

Fix this by setting `user: "<uid>:<gid>"` in your compose file to match the
owner of the host directories you're mounting. For example, on Synology you
can find your user's UID/GID with `id <your-username>` over SSH:

```yaml
services:
  gestur:
    image: ghcr.io/sam-leishman/gestur:latest
    user: "1026:100"
    volumes:
      - /volume1/gestur:/images:ro
      - /volume1/docker/gestur/data:/data
    # ...
```

## Configuration

Gestur is configured entirely through environment variables. All variables
with defaults are optional.

| Variable             | Default (prod / dev)                | Description                                                                                             |
| -------------------- | ------------------------------------ | --------------------------------------------------------------------------------------------------------- |
| `IMAGE_DIR`          | `/images` / `./DEV_MOUNTS/images`    | Directory containing your reference images. Read-only is fine.                                            |
| `DATA_DIR`           | `/data` / `./DEV_MOUNTS/data`        | Directory for the SQLite database, generated auth secret, and thumbnail cache. Must be writable.           |
| `DATABASE_URL`       | `<DATA_DIR>/gestur.db`               | Overrides the SQLite database file location.                                                               |
| `PORT`               | `3000` / `5173`                      | Port the server listens on.                                                                                 |
| `BETTER_AUTH_SECRET` | auto-generated into `<DATA_DIR>/.auth-secret` | Secret used to sign sessions. Set this explicitly in production if you want it independent of `DATA_DIR`, or just let it persist alongside your data volume. |
| `AUTH_ALLOWED_HOSTS` | `""`                                  | Comma-separated list of additional hosts/origins allowed to serve the app (e.g. a domain behind a reverse proxy). `localhost:*` is always allowed.    |
| `SETUP_TOKEN`        | `""` (disabled)                       | If set, required on the first-run `/setup` page before an admin account can be created.                    |

> In the Docker image, `IMAGE_DIR` and `DATA_DIR` default to `/images` and
> `/data`, which is why the compose example above mounts volumes to those
> exact paths. You generally shouldn't need to override them when using
> Docker — just change what's mounted on the host side.

## Accounts and roles

There is no public registration. On first launch (no users in the database)
every page redirects to `/setup`, where you create the admin account. Set
`SETUP_TOKEN` to require a token on that form.

- `admin`: manages users (`/admin/users`), and has access to Browse, Data,
  and edits to global data (subjects, fields, image titles, relinking, bulk
  actions).
- `user`: can draw, like, view stats, and tag images in the session modal.

Role definitions and the admin-only route lists live in
`src/lib/permissions.ts`.

If you lock yourself out, set a user's role directly in the database:

```sql
UPDATE user SET role = 'admin' WHERE username = '...';
```

## Backups

Everything that matters lives in `DATA_DIR` (the SQLite database and auth
secret) — back up that directory. Your `IMAGE_DIR` should be backed up
separately as part of your own photo/reference library management, since
Gestur only reads from it.

## Reverse proxy / HTTPS

Gestur does not handle TLS itself. Put it behind a reverse proxy (e.g.
Caddy, Nginx, Traefik) for HTTPS, and add your public hostname to
`AUTH_ALLOWED_HOSTS` so auth requests aren't rejected.

## Development

Clone the repo and install dependencies:

```sh
npm install
```

Copy the example environment file and adjust as needed:

```sh
cp .env.example .env
```

Place some reference images in `DEV_MOUNTS/images` (created automatically if
missing), then start the dev server:

```sh
npm run dev

# or start the server and open the app in a new browser tab
npm run dev -- --open
```

After changing `src/lib/server/auth.ts` plugins, regenerate the auth/db
schema:

```sh
npm run auth:schema
npm run db:generate
```

### Useful scripts

| Script               | Description                                      |
| -------------------- | ------------------------------------------------- |
| `npm run dev`           | Start the dev server                               |
| `npm run build`         | Build a production bundle                          |
| `npm run preview`       | Preview the production build locally               |
| `npm run check`         | Type-check the project                             |
| `npm run lint`          | Check formatting and lint rules                    |
| `npm run format`        | Auto-format the codebase                           |
| `npm run db:push`       | Push the Drizzle schema to the database            |
| `npm run db:generate`   | Generate Drizzle migrations                        |
| `npm run db:migrate`    | Run Drizzle migrations                             |
| `npm run db:studio`     | Open Drizzle Studio to inspect the database         |
| `npm run auth:schema`   | Regenerate the better-auth schema                  |

## Tech stack

- [SvelteKit](https://svelte.dev/docs/kit) with the Node adapter
- [better-auth](https://www.better-auth.com/) for authentication
- [Drizzle ORM](https://orm.drizzle.team/) with SQLite (`better-sqlite3`)
- [Tailwind CSS](https://tailwindcss.com/)
</content>
