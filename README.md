# nicotind-ytdlp-addon

The **yt-dlp acquisition addon** for [NicotinD](https://github.com/kevinch3/NicotinD) — an
out-of-process HTTP addon speaking the **acquisition addon protocol v1**. It resolves audio from any
[yt-dlp](https://github.com/yt-dlp/yt-dlp)-supported URL (YouTube, SoundCloud, Bandcamp, …).

Core carries no yt-dlp code; register this addon by URL + token under **Extensions** and it becomes
the low-priority **catch-all** resolver (`urlPatterns: ['^https?://']`, `priority: -10`) — so specific
addons (archive.org, spotdl) win their URLs and yt-dlp takes everything else.

## How it works

`POST /addon/v1/jobs {intent:'url', url}` spawns `yt-dlp` (extract-audio, embed metadata, skip
unavailable playlist items), downloading into the addon's storage, and **reads its output as it
runs** (parsed with `@nicotind/addon-sdk`'s `downloader-output` parsers): `[download] Downloading
playlist: <name>` becomes the job's `title`, two `--print` markers (`TRACK_START::<artist - title>\t<path>`
at `before_dl`, `TRACK_DONE::…` at `after_move`) become one item per video **in that order** — the
path after the TAB pairs the landed file exactly — and when yt-dlp announced more items
(`Downloading item N of M`) than ever reached a marker, the remainder are `unavailable` placeholders.
So a 1-of-16 playlist reads "1 of 16", `partial`, with yt-dlp's own `ERROR:` lines, not a clean
"Done 1 of 1" (NicotinD #585; the addon used to run with `stdio: 'ignore'` and glob staging).
The embedded tags take the first of YouTube's credited `artists` (the rest are often composers, and
yt-dlp would join them all into one artist), the release year over the upload date, and an `Artist -
Title` split only when the left side is not bracketed (NicotinD #866). The genre tag is the music
genre or nothing, never YouTube's category (`Music`), and on a YouTube Music album playlist
(`list=OLAK5uy_…`) the track number falls back to the playlist position and the thumbnail is
center-cropped to its square cover and embedded (#4).
`--print` implies `--quiet`, so `--no-quiet` keeps the lines the title and count come from. Every
yt-dlp line is also written to the addon's log, so `docker logs` has the transcript. Items flip
`fileReady` and the bytes are served from `GET /addon/v1/jobs/:id/files/:itemId` — core's
`AddonJobPoller` fetches them and runs the same organize → scan pipeline every source uses.
`POST /addon/v1/jobs/:id/cancel` SIGTERMs yt-dlp and closes the job `cancelled`. YouTube bot-checks are mitigated by the
**bgutil PO-token provider** run as a **sidecar**; the addon image bakes the paired
`bgutil-ytdlp-pot-provider` yt-dlp plugin.

## The PO-token provider image

This repo also builds that sidecar: `pot-provider/Dockerfile` builds the upstream
[bgutil server](https://github.com/Brainicism/bgutil-ytdlp-pot-provider) from pinned source and the
`pot-provider` CI job publishes it as **`ghcr.io/kevinch3/nicotind-pot-provider:release`** (plus
`:bgutil-<version>`) on every push to `main`. It moved here from NicotinD core's release
(NicotinD #1315) with its name and `release` tag unchanged, so existing compose files keep working.
The [spotdl addon](https://github.com/kevinch3/nicotind-spotdl-addon) runs the same image beside its
own container.

The server's `ARG BGUTIL_VERSION` must equal the plugin pin in this repo's `Dockerfile` — a mismatch
starts fine and silently breaks YouTube downloads. `src/pot-provider-pin.test.ts` fails the build on
a mismatch, and the image carries the pin as the `org.nicotind.bgutil.version` label so the spotdl
addon can check its own pin against the published artifact:

```bash
docker buildx imagetools inspect ghcr.io/kevinch3/nicotind-pot-provider:release \
  --format '{{ index .Image.Config.Labels "org.nicotind.bgutil.version" }}'
```

Bump both `BGUTIL_VERSION` defaults (here and in the spotdl addon) together. The failure this guards
against is a provider that *starts* while minting invalid tokens, so smoke-test a bump against
YouTube's live attestation endpoint, not just "it builds":

```bash
docker build -t pot-test pot-provider
docker run -d --name pot-test -p 14417:4416 pot-test
curl -s -X POST http://127.0.0.1:14417/get_pot \
  -H 'content-type: application/json' -d '{"content_binding":"dQw4w9WgXcQ"}'
```

A `poToken` + `expiresAt` in the response means the provider is genuinely talking to YouTube. Two
deliberate deviations from upstream's `server/Dockerfile`, both so it builds without buildx: `/app` is
chowned before dropping to the `node` user, and `NPM_CONFIG_CACHE` points at a writable path.

The image pins **yt-dlp to the PyPI version current at build time** (`--build-arg YTDLP_VERSION`,
resolved by CI). It used to be "latest", which a cached Docker layer silently froze for weeks while
YouTube moved on — every media fetch 403'd (NicotinD #588). Rebuild the image to pick up a newer
yt-dlp; a local build needs the arg: `docker build --build-arg YTDLP_VERSION=$(curl -fsS https://pypi.org/pypi/yt-dlp/json | python3 -c 'import sys,json;print(json.load(sys.stdin)["info"]["version"])') .`

## Run (Docker)

```bash
docker run -d --name ytdlp-addon \
  -p 8586:8586 \
  -v /srv/ytdlp-addon:/data \
  -e YTDLP_ADDON_TOKEN=<a-long-random-secret> \
  -e POT_PROVIDER_URL=http://bgutil-provider:4416 \
  ghcr.io/kevinch3/nicotind-ytdlp-addon:edge
```

Tags: **`:edge`** is every build of `main` (what NicotinD core runs), **`:release`** is the newest
`v*` tag from now on, and `:X.Y.Z` holds one. CI rebuilds `:edge` every Monday when PyPI has a newer
yt-dlp, so YouTube fixes ship without a code change. The yt-dlp inside any image is on its label:

```bash
docker image inspect ghcr.io/kevinch3/nicotind-ytdlp-addon:edge \
  --format '{{ index .Config.Labels "org.nicotind.ytdlp.version" }}'
```

`:latest` still follows `main` for compose files that predate these tags, and will be dropped.

Then in NicotinD → **Extensions → Add addon**, register `http://<host>:8586` with the same token.

## Run without Docker

Needs Bun and a `yt-dlp` on `PATH` (or `YTDLP_ADDON_BINARY`). No root: if you can't install
yt-dlp with your package manager or a venv, its PyPI wheel runs directly with
`PYTHONPATH=yt_dlp-<ver>-py3-none-any.whl python3 -m yt_dlp`; point `YTDLP_ADDON_BINARY` at a
two-line wrapper script that does that.

```bash
bun install
YTDLP_ADDON_TOKEN=<a-long-random-secret> YTDLP_ADDON_HOST=127.0.0.1 bun run start
```

`YTDLP_ADDON_HOST=127.0.0.1` keeps it reachable only from this machine, which is all a
NicotinD on the same host needs. Register it under **Extensions → Add a remote addon** with
`http://127.0.0.1:8586` and the same token.

YouTube needs a JavaScript runtime and its challenge solver. The image ships Deno; without
Docker the addon hands yt-dlp the Bun it runs on (`--js-runtimes bun:<path>` plus
`--remote-components ejs:npm`, which fetches the solver from npm), provided your yt-dlp is
recent enough to list `--js-runtimes` in its `--help`. The startup line says which runtime it
picked. yt-dlp may warn that a Bun newer than the versions it has tested is "not supported";
resolves still work.

State goes to `$XDG_DATA_HOME/nicotind-ytdlp-addon` (`~/.local/share/nicotind-ytdlp-addon`)
when `/data` isn't writable; set `YTDLP_ADDON_DATA_DIR` to put it elsewhere. To keep it running,
a systemd user unit like NicotinD's own works the same way
([NicotinD docs/bare-metal.md](https://github.com/kevinch3/NicotinD/blob/master/docs/bare-metal.md)).

## Configuration

| Env var                     | Required | Default                 | Purpose                                           |
| --------------------------- | -------- | ----------------------- | ------------------------------------------------- |
| `YTDLP_ADDON_TOKEN`         | **yes**  | —                       | Bearer token core authenticates with              |
| `POT_PROVIDER_URL`          | —        | `http://127.0.0.1:4416` | bgutil PO-token provider sidecar base URL         |
| `YTDLP_ADDON_BINARY`        | —        | `yt-dlp`                | yt-dlp binary path                                |
| `YTDLP_ADDON_FORMAT`        | —        | —                       | yt-dlp format selector                            |
| `YTDLP_ADDON_COOKIES`       | —        | —                       | Netscape cookies.txt path, used when none was pasted in Settings (see below) |
| `YTDLP_ADDON_DATA_DIR`      | —        | `/data`, else `~/.local/share/nicotind-ytdlp-addon` | job ledger (`jobs.db`), survives restarts |
| `YTDLP_ADDON_DOWNLOADS_DIR` | —        | `<data dir>/downloads`  | staging dir                                       |
| `YTDLP_ADDON_PORT`          | —        | `8586`                  | HTTP listen port                                  |
| `YTDLP_ADDON_HOST`          | —        | `0.0.0.0`               | Listen address; `127.0.0.1` when NicotinD runs on the same host (keeps it off the LAN) |
| `YTDLP_ADDON_JS_RUNTIME`    | —        | this process's Bun      | Bun binary yt-dlp uses for YouTube's JS challenges; `none` keeps yt-dlp's default (Deno) |

Only `GET /addon/v1/manifest` and `GET /addon/v1/health` are unauthenticated; every other route
needs the bearer token.

## "Sign in to confirm you're not a bot"

YouTube refuses the *player request* for some videos, or for every video from a flagged IP. The
PO-token sidecar cannot help: a PO token only applies to the media fetch that comes after the player
request, so yt-dlp never gets far enough to use one. The fix is a signed-in session (NicotinD #2068).

**From the app** (Settings → Extensions → yt-dlp → *YouTube cookies*): in a private browser window,
sign in to YouTube with a spare Google account, open `youtube.com/robots.txt` in that same tab,
export its cookies as `cookies.txt` (Netscape format), close the window, and paste the whole file.
The field is write-only. The addon validates the paste, stores it at `<data dir>/cookies.txt` (0600),
and shows the result in the card's *YouTube cookies* status row, either as a count of cookies or as
the reason a paste was rejected. The textarea needs a NicotinD core with `multiline` config fields;
on an older core the input drops the newlines and the addon rejects the paste.

yt-dlp writes rotated cookies back to that file after each run, and core re-pushes its stored config
on every boot. A re-push of the *same* paste is therefore ignored (its hash is kept beside the file),
and only a new paste replaces the jar. With nothing pasted, `YTDLP_ADDON_COOKIES` (a file path) is
used, and the status row says when that path does not exist.

## Develop

```bash
bun install
bun run typecheck   # tsc --build
bun run test        # bun:test — resolve engine (injected spawner) + protocol server
```

> The addon depends on `@nicotind/addon-sdk`. The `url` job intent it uses shipped in core but is
> pending in the published SDK; once `@nicotind/addon-sdk@^0.1.1` is out, bump the dep and drop the
> one `as unknown as` cast in `src/job-store.ts`.

## License

AGPL-3.0-only, matching NicotinD.
