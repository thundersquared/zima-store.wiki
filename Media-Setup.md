How each piece works is explained in [[Media Automation]]. If a step fails,
check [[Media Troubleshooting]].

Every setup starts with the same three steps: folders, Jellyfin, and
qBittorrent VPN. Then follow one of two options: Option A pieces together the
separate apps, and Option B uses HolyArrs alone. Wherever an app asks for
another app's address, use host `host.docker.internal`, the port below, and no
SSL. Each app's ZimaOS tile opens its web interface.

| App | Port | Used by | Provides |
| --- | --- | --- | --- |
| Jellyfin | 8097 | Both | Libraries, accounts, and an API key |
| qBittorrent VPN | 8090, proxy 8888 | Both | Downloads and VPN proxy |
| Sonarr | 8989 | Option A | TV; API key for Prowlarr, Bazarr, and Seerr |
| Radarr | 7878 | Option A | Movies; API key for Prowlarr, Bazarr, and Seerr |
| Prowlarr | 9696 | Option A | Indexers for Sonarr and Radarr |
| Bazarr | 6767 | Option A | Subtitles |
| Seerr | 5055 | Option A | Requests |
| HolyArrs | 6262 | Option B | The five apps above, plus music |
| FlareSolverr | 8191 | Both, optional | Bot checks for Prowlarr or HolyArrs |

## Common Steps

1. **Prepare folders.** On the ZimaOS host, as root, create the media and
   config folders and give them to the default `PUID:PGID` (use your own IDs
   if you changed them). This covers both options; folders of apps you do not
   install stay empty:

   ```sh
   mkdir -p /DATA/Media/Downloads /DATA/Media/TV /DATA/Media/Movies \
     /DATA/Media/Music /DATA/AppData/gluetun
   for app in qbittorrent sonarr radarr prowlarr bazarr seerr holyarrs; do
     mkdir -p "/DATA/AppData/$app/config"
   done
   chown -R 1000:1000 /DATA/Media/Downloads /DATA/Media/TV /DATA/Media/Movies \
     /DATA/Media/Music /DATA/AppData/qbittorrent /DATA/AppData/sonarr \
     /DATA/AppData/radarr /DATA/AppData/prowlarr /DATA/AppData/bazarr \
     /DATA/AppData/seerr /DATA/AppData/holyarrs
   ```

   Keep Downloads and the library folders on the same disk, or imports become
   copies.

2. **Jellyfin.** Install it, finish its setup wizard, and add the libraries:
   Movies from `/DATA/Media/Movies`, Shows from `/DATA/Media/TV`, and, with
   Option B, Music from `/DATA/Media/Music`. Under Dashboard, API Keys, create
   a key for the apps that refresh Jellyfin after each import.

3. **qBittorrent VPN.** Before installing, set `VPN_SERVICE_PROVIDER` to your
   provider's Gluetun name and fill its WireGuard (`WIREGUARD_*`) or OpenVPN
   (`OPENVPN_*`) credentials as its
   [Gluetun wiki page](https://github.com/qdm12/gluetun-wiki/tree/main/setup/providers)
   describes. Set `HTTPPROXY_USER` and `HTTPPROXY_PASSWORD`. After installing:
   - The gluetun container log should end with `Public IP address is ...`
     showing a VPN address, not your own. If it keeps restarting the VPN, the
     provider or credentials are wrong, and qBittorrent stays stopped.
   - Read the temporary `admin` password from the qbittorrent container log
     and log in on port 8090.
   - Under Tools, Options, Web UI, set a permanent username and password.
   - Under Tools, Options, Downloads, set Default Torrent Management Mode to
     Automatic and Default Save Path to `/DATA/Media/Downloads`, so each
     category downloads into its own subfolder.
   - If your provider forwards a port, set it in `FIREWALL_VPN_INPUT_PORTS`
     and under Tools, Options, Connection, Listening Port.

## Option A: Separate Apps

1. **Sonarr.** On first open, choose Forms authentication and create a login.
   Then, under Settings:
   - Media Management: add root folder `/DATA/Media/TV`. With Show Advanced
     on, keep Use Hardlinks instead of Copy enabled.
   - Download Clients: add qBittorrent with port 8090, the qBittorrent login,
     and category `tv-sonarr`.
   - Connect: add Emby / Jellyfin with port 8097, the Jellyfin API key, and
     Update Library on, so Jellyfin shows new episodes right after import.
   - General: copy the API key for the next steps.

2. **Radarr.** Repeat step 1 with root folder `/DATA/Media/Movies` and
   category `radarr`, then copy its API key.

3. **Prowlarr.** On first open, create a login. Then:
   - Settings, Indexers, Indexer Proxies: add Http with port 8888, the
     `HTTPPROXY_USER` and `HTTPPROXY_PASSWORD` from common step 3, and tag
     `vpn`. Test it before saving.
   - Settings, Apps: add Sonarr and Radarr. Prowlarr Server is
     `http://host.docker.internal:9696`; the servers are
     `http://host.docker.internal:8989` and
     `http://host.docker.internal:7878`, each with its API key.
   - Optional, for indexers behind a bot check: install FlareSolverr with
     `PROXY_USERNAME` and `PROXY_PASSWORD` set to the same proxy login. Add
     Settings, Indexers, Indexer Proxies, FlareSolverr with host
     `http://host.docker.internal:8191/` and tag `flaresolverr`.
   - Indexers, Add Indexer: add your indexers, each with tag `vpn` so searches
     go through the VPN, plus tag `flaresolverr` on those behind a bot check.
     Prowlarr uses both proxies together on such an indexer. Prowlarr syncs
     the indexers to Sonarr and Radarr, which then list them under Settings,
     Indexers.

4. **Bazarr.** Under Settings, General, turn on Forms authentication. Under
   Settings, Sonarr and Settings, Radarr, enable each with port 8989 or 7878
   and its API key. Under Settings, Languages, create a language profile and
   make it the default for series and movies, then add subtitle sources
   under Settings, Providers. Bazarr writes subtitles next to each video,
   where Jellyfin finds them.

5. **Seerr.** In the setup wizard, choose Jellyfin, enter port 8097, and sign
   in with your Jellyfin admin account, then sync and enable the Movies and
   Shows libraries. Afterwards, set the Jellyfin external URL under Settings,
   Jellyfin to the address you open Jellyfin on, for example
   `http://192.168.1.10:8097`, so Play links work. Under Services, add
   Radarr (port 7878, root folder `/DATA/Media/Movies`) and Sonarr (port 8989,
   root folder `/DATA/Media/TV`) with their API keys, pick a quality profile,
   and mark each as the default server. Import Jellyfin users under Users to
   let them request.

6. **Test it.** Request a movie in Seerr. It should show in Radarr under
   Activity, then in qBittorrent under the `radarr` category. When it
   finishes, Radarr imports it into `/DATA/Media/Movies`, Jellyfin adds it,
   and Seerr marks it Available.

## Option B: HolyArrs

1. **Owner account.** Open port 6262 right after installing HolyArrs and
   create the owner; until then, anyone on the LAN who opens it first takes
   the app over. Copy `/DATA/AppData/holyarrs/config/holyarrs.key` somewhere
   safe; without it, a restored backup cannot read the stored passwords.

2. **Setup wizard.**
   - Coming from other apps: pick Start fresh, or Bring my apps to copy titles
     and settings from existing Sonarr, Radarr, Lidarr, or Overseerr installs.
     HolyArrs only reads them; stop those apps afterwards so the two do not
     manage the same files.
   - Where's your media: turn on what you collect and type
     `/DATA/Media/Movies`, `/DATA/Media/TV`, and `/DATA/Media/Music`.
   - Which app downloads: choose qBittorrent with address
     `http://host.docker.internal:8090` and the qBittorrent login (or a
     qBittorrent API key), then Test. Its category defaults to `holyarrs`.
   - Where should we search: skip for now, so every Source is added with the
     VPN proxy in the next step.

3. **Sources through the VPN.** Under Settings, Sources, add a built-in site,
   or a Prowlarr or Jackett feed if you run one. Under its advanced options,
   set Proxy to `http://USER:PASSWORD@host.docker.internal:8888` with the
   `HTTPPROXY_USER` and `HTTPPROXY_PASSWORD` from common step 3, and turn on
   Proxy may be on the local network. A Source without a proxy searches from
   your own connection.

4. **FlareSolverr (optional).** A Source behind a bot check shows Blocked.
   Install FlareSolverr with `PROXY_USERNAME` and `PROXY_PASSWORD` set to the
   same proxy login. In HolyArrs, open System, Plugins, install the
   FlareSolverr plugin, and approve it. In the plugin, add
   `host.docker.internal:8191` under Also allow your own server; under its
   Settings, set FlareSolverr address to `http://host.docker.internal:8191`.
   Then retype the key of each Source that has one, and press Try now on the
   blocked Source. HolyArrs keeps the cookie and calls the site directly
   until the next check.

5. **Jellyfin.** Under Settings, Media servers, add Jellyfin with address
   `http://host.docker.internal:8097` and the Jellyfin API key, then Test.
   Keep An import, A rename, and A delete on, so Jellyfin refreshes the
   affected folder right away. For an Open in Jellyfin button, set Address
   for browsers to the address you open Jellyfin on, for example
   `http://192.168.1.10:8097`. Turn on ID files for Jellyfin under Settings,
   Naming so Jellyfin matches each title by its IDs.

6. **Subtitles and family.** Under Settings, Subtitles, add your languages and
   at least one subtitle site. To let others request, open `/welcome`, say yes
   to family, and invite them; an invite can also create their Jellyfin
   account.

7. **Test it.** Request a movie in HolyArrs. It should appear in qBittorrent
   under the `holyarrs` category. When it finishes, HolyArrs imports it into
   `/DATA/Media/Movies`, Jellyfin adds it, and the request shows as available.
