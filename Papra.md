Compose definition: [`Apps/Papra`](https://github.com/thundersquared/zima-store/tree/main/Apps/Papra). Scans come from [[Scanservjs]].

Papra uses the rootless image and runs as `PUID:PGID` with every capability
dropped, so `/DATA/AppData/papra` (with a `db` subdirectory) and
`/DATA/Media/Documents` must exist and be owned by those IDs before install.
It refuses to start until `AUTH_SECRET` is set to a non-default value of at
least 32 characters, and `APP_BASE_URL` must match the address used in the
browser. Registration stays open until `AUTH_IS_REGISTRATION_ENABLED` is set
to `false`; create the first account, then close it. Outgoing email stays in
dry-run mode, so invitations and password resets are not delivered.

Papra OCRs uploads with tesseract.js in the `DOCUMENTS_OCR_LANGUAGES` languages
(comma separated, `eng` by default). The image has no Tesseract data, and
tesseract.js only caches language files in Papra's working directory `/app`,
which is read-only for the app user and holds the web client, so it cannot be
mounted over. Each language is therefore downloaded from `cdn.jsdelivr.net` on
every OCR run unless `/app/<lang>.traineddata` is bind-mounted. English is
mounted read-only from `/DATA/AppData/papra/tessdata/eng.traineddata`; add one
mount per extra language. Papra 26.7.0 exits when a language download fails
(tesseract.js raises it as an uncaught exception), so an unmounted language
without outbound HTTPS turns every OCR run into a container restart. A missing
mounted file still falls back to the download, but
Docker leaves an empty directory at the missing path, which has to be removed
before the file is downloaded there.

Papra's ingestion folder is enabled and mounted on `/DATA/Media/Scans`, the
scanservjs output. Papra only imports files inside a subfolder named after an
organization ID and deletes each file once imported, so top-level scans are
left alone. To import scans automatically, create
`/DATA/Media/Scans/<organization-id>` owned by `PUID:PGID` and point the
scanservjs scans volume at it. Papra deletes files there after import, so they
also disappear from the scanservjs file list.
