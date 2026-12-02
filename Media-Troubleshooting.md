Fixes for the media stack set up in [[Media Setup]].

- Sonarr, Radarr, or HolyArrs cannot reach qBittorrent: check that the gluetun
  container is healthy. If gluetun was recreated alone, restart the whole
  qBittorrent VPN app.
- Imports or downloads fail with "Permission denied": run
  `docker exec -u abc thundersquared-qbittorrent-qbittorrent-1 id` (or the
  same for Sonarr, Radarr, or Prowlarr). `uid=911` means the app got an empty
  `PUID`; set `PUID` and `PGID` to `1000` and restart it. Otherwise the folders
  from common step 1 are not owned by `PUID:PGID`.
- Imports are copies, and disk use doubles: Downloads and the library are on
  different disks, or hardlinks are off in Sonarr or Radarr.
- Searches fail only through the proxy: check the proxy login in Prowlarr or
  the HolyArrs Source, or remove the proxy from that indexer or Source to test
  it directly. In HolyArrs, an error that the proxy is on the local network
  means Proxy may be on the local network is off.
- Seerr keeps restarting right after install: its config folder is not owned
  by `PUID:PGID`, and Seerr cannot fix that itself.
- HolyArrs logs that it could not switch to `PUID:PGID`: its four
  capabilities were removed. Reinstall it from the store, or add back
  `CHOWN`, `DAC_OVERRIDE`, `SETGID`, and `SETUID`.
- An indexer or Source still fails its bot check with FlareSolverr: check the
  FlareSolverr log. A proxy error means the proxy login is wrong or
  qBittorrent VPN is down; a captcha means FlareSolverr cannot solve that
  site.
