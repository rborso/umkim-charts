# servarr

One chart for the media stack: Seerr, Jellyfin, Sonarr, Radarr, Prowlarr,
qBittorrent and FlareSolverr, wired together on a shared media volume. Config
volumes use a RWO class; media uses the platform's RWX/shareable class
(`ReadWriteMany` on HA, `ReadWriteOnce` on a single node). The umkim-thin
catalog fills both from the install form.

The chart deploys upstream images; the bootstrap Job configures the apps through
their APIs. It does not vendor upstream application source. See the
`bootstrap` values for the optional image/Job; the platform console normally
builds/imports it for the pinned node.

## Language

The media stack's default language is English. The console install form and the
chart's `bootstrap.mediaLanguage` accept English, Hungarian, and the other
supported Radarr languages. It controls the Seerr original language, the
Radarr/Sonarr language profile, and Jellyfin's first-run language.

## License

The **chart source** is Apache-2.0, part of umkim-thin.

| Component | License |
|---|---|
| Seerr | MIT |
| Jellyfin | GPL-2.0 |
| Sonarr | GPL-3.0 |
| Radarr | GPL-3.0 |
| Prowlarr | GPL-3.0 |
| qBittorrent | GPL-2.0-or-later source; GPL-3.0-or-later binary with OpenSSL exception |
| FlareSolverr | MIT |
| Bindery | MIT |
| Calibre-Web Automated | GPL-3.0 |
| Jellyfin LDAP plugin | MIT |
| Jellyfin Subtitle Extract plugin | GPL-3.0 |
| LinuxServer.io image packaging | GPL-3.0 |

See [`../LICENSES.md`](../LICENSES.md) for sources and notices.

## qBittorrent image pin

`apps.qbittorrent.tag` stays on the `5.3.1-libtorrentv1` LinuxServer build
(qBittorrent 5.3.1 with libtorrent 1.2.20), not the default libtorrent 2.1.3
build. libtorrent 2.1.x can count a finished download as >100% complete while
unverified, leaving the torrent in `stalledDL` so Radarr/Sonarr never import
it (qBittorrent issue #25123). The `-libtorrentv1` tag avoids the bug without a
qBittorrent config downgrade; raise the tag again only once a 5.3.x release
ships the libtorrent fix. Also cap `bootstrap.qbittorrentLimits.maxActiveDownloads`
for single-HDD/NFS media volumes so a large batch does not overload storage I/O.

## Persistence

Each app keeps its configuration on its `<app>-config` PVC, mounted at
`/config`. Seerr's image defaults to `/app/config`, so the chart sets
`CONFIG_DIRECTORY=/config` and gives its pod `fsGroup: 1000` (the image runs as
UID 1000). When upgrading from a chart before 0.3.3, copy the old container's
`/app/config` onto the PVC **before** the upgrade; otherwise Seerr starts at
first-run setup and only the copy can restore it.

## Jellyfin subtitle extraction and playback stalls

`apps.jellyfin.subtitleExtraction.enabled` (default `true`) installs the
official **Subtitle Extract** plugin during Jellyfin's init container and
pre-extracts embedded text subtitles on a schedule. It also mounts a small
ffmpeg wrapper and sets Jellyfin's `FFMPEG_PATH`.

This exists because Jellyfin reads the entire media file to extract embedded
subtitles; on shared storage (the NFS media volume backed by an HDD) that
concurrent read competes with the DirectStream playback read and causes brief
playback stalls (1–3 seconds, typically on the first play of an uncached
episode/movie).

The wrapper does **not** throttle extraction with a fixed low `-readrate`:
that made 55-minute episodes take longer than Jellyfin's default 30-minute
`SubtitleExtractionTimeoutMinutes`, so every file failed at 30 minutes,
partial `.srt` files were deleted, the task retried the next file, and
playback fell back to on-the-fly extraction again. Instead:

- Before extracting subtitles, the wrapper checks Jellyfin's local
  `/Sessions` API (using the bootstrap Secret's admin credentials) and waits
  while any `NowPlayingItem` session is active. Extraction then runs at full
  speed only when nobody is watching, so it cannot starve playback I/O.
- The init container raises `SubtitleExtractionTimeoutMinutes` in
  `/config/encoding.xml` (`timeoutMinutes`, default 360) so a large file is
  not killed and its partial cache deleted.
- `readRate` remains available as an optional ffmpeg `-readrate` cap (`0`
  by default, meaning full speed).
- Graphical/image subtitles are skipped (the plugin default would extract
  large PGS tracks); switch `includeGraphicalSubtitles` to `true` if needed.
  The scheduled task runs on startup and every `intervalMinutes` (default 60).

## Bootstrap

The optional `bootstrap` hook Job uses the servarr-bootstrap image to configure
qBittorrent, Prowlarr, Sonarr, Radarr, Jellyfin and Seerr. It is safe to rerun;
it reconciles the existing state rather than creating duplicate accounts.

## Books (optional)

`apps.bindery.enabled` and `apps.calibreweb.enabled` (both off by default) add
an ebook pipeline on the same indexers and download client: Bindery follows
authors and grabs through Prowlarr/qBittorrent, then mirrors each import into
Calibre-Web Automated's ingest folder on the shared media volume
(`books-ingest/`), where it is converted (AZW3 for Kindle by default settings)
and served from the single Calibre library (`calibre-library/`). Both apps sit
behind the portal: Bindery uses proxy auth (`Remote-User`, auto-provisioned
accounts; the catalog sets `BINDERY_TRUSTED_PROXY` to the pod CIDR, plus the
node IP on single-node servicelb installs where that is the peer Traefik
arrives from — direct Helm installs must set the equivalent list), and
Calibre-Web Automated uses its reverse-proxy auth with auto-create. The
bootstrap also wires Bindery's profiles from the stack's media language,
like Seerr's: the default metadata profile allows only that language
(catalogue sync, search filter and import check all enforce it; per-book
locked languages still add their own), and the default E-Book quality
profile ranks EPUB first and PDF (including OCR scans) last — allowed, but
grabbed only when no better format is on offer. Enable with:

```bash
helm upgrade servarr charts/apps/servarr \
  --set apps.bindery.enabled=true --set apps.calibreweb.enabled=true
```

The bootstrap Job then registers Bindery with Prowlarr, adds the qBittorrent
books client and category, sets Bindery's CWA ingest path, and configures
Calibre-Web Automated (admin password from the bootstrap Secret, uploads on,
reverse-proxy auth on). Direct pod access to Calibre-Web Automated trusts the
`Remote-User` header like any reverse-proxy auth app: route it only through
the portal (the catalog route allows only the `authelia` exposure).

### Book catalogue requester (optional)

`apps.catalogue.enabled` (off by default) adds the household book
requester: a catalogue search page for Hungarian books, backed by the
external hu-catalogue metadata API (the dataset lives outside this chart on
its own host, served read-only with a bearer key). The requester presents
that catalogue (plus an OpenLibrary fallback merge), duplicate-checks
against Bindery by ISBN/title+author, and files requests as Bindery manual
books. Requests are ebooks only. Behind the portal like Bindery: it requires
the `Remote-User` header Authelia stamps and must only be routed through
the portal. Configuration is `apps.catalogue.apiUrl` + `apps.catalogue.apiKey`,
stored in the chart-created `<release>-catalogue` Secret (preserved across
upgrades; rotate by updating that Secret and restarting the pod). Enable
with the books components:

```bash
helm upgrade servarr charts/apps/servarr \
  --set apps.bindery.enabled=true --set apps.calibreweb.enabled=true \
  --set apps.catalogue.enabled=true \
  --set apps.catalogue.apiUrl=https://api.otthol.hu \
  --set apps.catalogue.apiKey=hkc_prod_...
```

The request log (including catalogue misses — the demand signal for the
metadata dataset) is appended on the component's config PVC at
`/config/catalogue-requests.jsonl`.

#### Book indexers that only advertise the Books parent

Prowlarr filters Torznab categories strictly. Bindery narrows a book search to
the standard ebook child (7020), so a definition that maps its ebook categories
only to the `Books` parent (7000) — nCore is one — answers an empty feed, and
the search reports "no results" with no error anywhere. Such trackers need
Bindery's per-indexer **Include parent categories** option, which sends 7000
alongside the child. The requester enables that automatically for book indexers
that carry no 7xxx parent (checked at most once per ten minutes, before a book
is added). Indexers added with a parent already present need nothing. Upstream
fix for the definition itself: `docs/upstream/prowlarr-indexers-ncore-ebook-category.md`.

Operational settings for a book indexer are reconciled by the requester
itself: it creates/assigns the **Interactive Only** app profile (Sonarr/Radarr
RSS polling must not spend a book tracker's quota) and fills in a **Query
Limit** when the indexer has none — `apps.catalogue.bookIndexerQueryLimit`,
default 100 per day, because a tracker scraped without a cap answers 429 and
drops out of search. An explicit operator value is never overwritten.

#### Patched Bindery image (optional)

`patches/bindery/` in the platform repository holds three small patches applied
when the platform builds its own Bindery image: `BINDERY_INDEXER_MIN_INTERVAL`
(paces indexer requests, search *and* torrent fetch, so a tracker that is
scraped is not tripped into 429), `BINDERY_OPENLIBRARY_BASE_URL` /
`…_COVER_URL` (point metadata at a compatible catalogue) and `.prc` as an
importable book file. Build with
`BINDERY_VERSION=v1.56.0 ./ci/build-images.sh` and set
`apps.bindery.image/tag` to that image. With the `.prc` patch in place, set
`apps.catalogue.binderyPrcImport=true` so the requester ranks a `.prc` above a
PDF. Stock Bindery ignores the two environment variables and refuses `.prc`,
so the defaults stay off.

Release **format** is chosen by verified content, not by the release name: the
requester reads each candidate's `.torrent` through Prowlarr (it needs
`PROWLARR_API_KEY`, wired from the chart's api-keys Secret) and picks the best
ebook it can prove — EPUB before AZW3/MOBI, PDF last, and a release whose file
name carries the Hungarian title before an untagged English edition. Adds go
through with `searchOnAdd: false` so Bindery's format-blind auto-search does
not grab first. Without the Prowlarr key (or for usenet releases) the
requester falls back to Bindery's own selection.
