# Distributed Sync for Obsidian

Self-hosted synchronization for Obsidian vaults, implemented as an Obsidian plugin and a Cloudflare Worker backend.

> **Status:** Public and self-hosted. Start with a disposable vault and a staging Worker; a sync system should not be introduced first against the only copy of important notes.

## Architecture

- **Obsidian plugin:** scans the vault, keeps a durable local index, pushes and pulls changes, and exposes settings and diagnostics.
- **Cloudflare Worker:** provides the authenticated `/v1` sync API.
- **Cloudflare D1:** stores paths, revisions, change sequence numbers, tombstones, and device-token hashes.
- **Cloudflare R2:** stores file content as SHA-256-addressed blobs.

Clients authenticate with per-device bearer tokens. The bootstrap secret is used to enroll the first device and should not be stored in the vault.

## Behavior

- Synchronizes files across desktop and mobile Obsidian clients.
- Uses revision and sequence metadata to reconcile offline changes.
- Three-way merges non-overlapping Markdown edits.
- Preserves overlapping or binary conflicts as sibling conflict files instead of silently overwriting either side.
- Tracks renames and deletions and exposes local diagnostics for troubleshooting.

## Requirements

- Obsidian 1.7.2 or newer
- Node.js 24 and npm for source builds
- A Cloudflare account with Workers, D1, and R2

## Deploy the backend

Install the locked workspace dependencies:

```sh
npm ci --ignore-scripts
```

Create the Cloudflare resources from `server/`:

```sh
cd server
npx wrangler login
npx wrangler d1 create obsidian-sync-db
npx wrangler r2 bucket create obsidian-sync-blobs
```

Replace the D1 database ID in `server/wrangler.jsonc` with the ID returned by Cloudflare, then initialize and deploy:

```sh
npx wrangler d1 execute obsidian-sync-db --remote --file=./schema.sql
npx wrangler secret put API_KEY
npx wrangler deploy
```

Enroll the first device by sending `POST /v1/tokens` to the Worker with the bootstrap secret in `X-Api-Key` and a JSON body such as `{"name":"Laptop"}`. Store the returned bearer token securely, then enter the Worker URL and device token in the plugin settings.

## Build the plugin

From the repository root:

```sh
npm run check
npm run build
npm test
npm run package
```

The plugin manifest identifies the install directory as `distributed-sync`. Release assets are `main.js` and `manifest.json`.

## Local Worker smoke test

```sh
npx wrangler d1 execute obsidian-sync-db --local --file server/schema.sql   --config server/wrangler.jsonc --persist-to .local-sync-test
npx wrangler dev --local --ip 127.0.0.1 --port 8787   --config server/wrangler.jsonc --persist-to .local-sync-test   --var API_KEY:qa-only-bootstrap-fixture
```

In a second terminal:

```sh
node test/workerd-smoke.mjs
```

## Data-safety boundaries

- Empty directories and excluded paths such as `.obsidian` are not synchronized.
- The backend represents one shared vault access domain; it does not provide per-folder authorization.
- Content is protected in transit and by Cloudflare account controls, but the project does not add client-side end-to-end encryption.
- Conflict handling reduces overwrite risk but cannot prove safety for every filesystem, crash, or device interleaving.
- Review diagnostics before sharing them; never publish vault content, bearer tokens, or bootstrap secrets.

See `KNOWN-LIMITATIONS.md` and `DIAGNOSTICS.md` before using the project with real data.

## License

MIT — see [LICENSE](LICENSE).
