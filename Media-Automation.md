The media apps form one pipeline that ends in Jellyfin: requests come in,
releases are searched, qBittorrent VPN downloads them through the VPN, and
finished files are imported into the Jellyfin library. The request, search,
import, and subtitle steps come in two interchangeable forms:

- **Separate apps**: Seerr takes requests, Sonarr (TV) and Radarr (movies)
  search the indexers Prowlarr syncs to them and import downloads, and Bazarr
  fetches subtitles. Six tiles, logins, and update cycles, with the most
  control and the largest community.
- **HolyArrs**: one app on TCP 6262 does all of the above, plus music in
  place of Lidarr, with one login and built-in search sites. Leaner on memory
  and setup, but young and maintained by a smaller team.

Both use qBittorrent VPN and Jellyfin. Pick one form per library: Sonarr or
Radarr and HolyArrs managing the same folders would import, rename, and
upgrade the same files twice. Every app is a separate store entry with its own
tile, version, and update. They talk to each other through their published
ports at `host.docker.internal`, which every app except qBittorrent maps to
the ZimaOS host, so no LAN address is hard-coded. The app tips list the exact
host, port, and path for every connection. To install the stack, follow
[[Media Setup]]; when something breaks, see [[Media Troubleshooting]].

## Folders and Permissions

All media apps share one layout, mounted at the same path inside every
container, so no remote path mappings are needed:

- `/DATA/Media/Downloads`: qBittorrent downloads, in one subfolder per
  category (`tv-sonarr` and `radarr`, or `holyarrs`).
- `/DATA/Media/TV`, `/DATA/Media/Movies`, and, with HolyArrs,
  `/DATA/Media/Music`: library folders; add these, not `/DATA/Media`, as
  Jellyfin libraries.

Sonarr, Radarr, and HolyArrs mount `/DATA/Media` as one bind mount so imports
are hardlinks: a finished torrent keeps seeding from Downloads while Jellyfin
reads the same data blocks from the library, without a copy. Hardlinks need
Downloads and the library folders on the same filesystem. Every app runs as
`PUID:PGID` (1000:1000 by default), and those directories plus each app's
`/DATA/AppData` directory must be owned by those IDs. Seerr starts directly as
that user with every capability dropped, so it cannot fix ownership itself.
HolyArrs starts as root with only `CHOWN`, `DAC_OVERRIDE`, `SETGID`, and
`SETUID`, gives its own `/config` to `PUID:PGID`, then switches to that user
for good and refuses to keep running as root. Sonarr, Radarr, Bazarr, and
HolyArrs can write anywhere in `/DATA/Media`, including the Documents and
Scans folders of other apps; qBittorrent sees only Downloads.

## VPN and Kill Switch

qBittorrent shares the network namespace of a Gluetun container
(`network_mode: service:gluetun`), so it has no interface besides the VPN
tunnel. Gluetun's firewall drops everything outside the tunnel, which makes it
a kill switch: when the VPN is down, torrents stop instead of falling back to
the ISP connection, and DNS goes over DNS-over-TLS through the tunnel.
qBittorrent starts only after Gluetun's health check passes. Gluetun keeps
`NET_ADMIN` and `/dev/net/tun` for the tunnel and firewall, `NET_RAW` for
its ICMP health check, and `CHOWN`, `DAC_OVERRIDE`, and `SETUID`, which its
OpenVPN mode needs to write its config and drop OpenVPN to a non-root user.
No provider is preset: `VPN_SERVICE_PROVIDER` is empty, so the VPN, and with
it qBittorrent, stays down until the user picks a provider and fills its
WireGuard or OpenVPN credentials. Credentials are stored in the app's
environment, so treat ZimaOS app settings and backups as sensitive. Gluetun
recreated on its own leaves qBittorrent without a network until the app
restarts. Without provider port forwarding, no inbound peer port is open.

## Search Proxy

Gluetun also runs an HTTP proxy on TCP 8888 that exits through the VPN, so
indexer searches can avoid ISP DNS and site blocks too. Prowlarr only uses it
for indexers tagged with its indexer proxy, and HolyArrs only for Sources whose
Proxy field points at it. The proxy has no password until `HTTPPROXY_USER` and
`HTTPPROXY_PASSWORD` are set; until then anyone on the LAN can use the VPN
through it. Metadata and artwork lookups of every app, and Jellyfin, connect
directly.

## FlareSolverr

FlareSolverr is optional for both forms. Some indexers sit behind a Cloudflare
or DDoS-Guard bot check; Prowlarr and the HolyArrs FlareSolverr plugin hand
those pages to FlareSolverr, which opens them in a headless Chromium and
returns the cookies. Its browser uses the qBittorrent VPN proxy through
`PROXY_URL`, so sites see the same VPN address as the searches that follow,
and with the tunnel down its requests time out instead of leaving directly.
Prowlarr passes only its own global proxy setting to FlareSolverr, which is
usually empty, so FlareSolverr falls back to `PROXY_URL`. FlareSolverr has no
authentication: anyone who reaches TCP 8191 can make it open pages through the
VPN. At the default `info` level it also writes each request, including the
proxy username and password, to its container log. It keeps no state, runs as
its image's unprivileged user with every capability dropped, and holds browser
profiles in a 256 MB RAM-backed `/tmp`.

## HolyArrs Direct Connections

HolyArrs has two more direct connections. Its seeder check asks the public
trackers named in each torrent for seeder counts over UDP, sending the
torrent's info hash from the host's own address, which would reveal torrent
activity outside the VPN, so the store sets `HOLYARRS_TRACKER_CHECK=off`.
Title details come from the HolyArrs metadata server, `api.holyarrs.com`,
unless Settings, Metadata switches to your own TMDB key or off. The store also
sets `HOLYARRS_UPDATE_CHECK=off`, because updates come through the store.

## Accounts and Keys

Sonarr, Radarr, and Prowlarr require their own login on first open, and Bazarr
offers one; their API keys control downloads, so keep every port in this group
on a trusted LAN. qBittorrent prints a temporary password on each start until a
permanent one is set. Seerr signs users in with their Jellyfin accounts.
HolyArrs has no default account: whoever opens port 6262 first becomes the
owner, so finish its setup right after installing. It encrypts the passwords
and keys it stores with `/DATA/AppData/holyarrs/config/holyarrs.key`, which its
own backups leave out; keep a copy of that file elsewhere.

## Versions

The qBittorrent VPN version follows the qBittorrent image. A Gluetun-only
update changes the app content but not its version, so ZimaOS may not offer it
until the next qBittorrent release, the same limitation as a digest-only
rebuild described under [Updates](https://github.com/thundersquared/zima-store#updates). LinuxServer publishes stale qBittorrent
(`14.3.9`, `20.04.1`) and Sonarr (`5.14`) tags that sort above current
releases, so `renovate.json5` excludes them.
