Compose definition: [`Apps/MySpeed`](https://github.com/thundersquared/zima-store/tree/main/Apps/MySpeed).

MySpeed starts without password protection. Keep its HTTP port on a trusted LAN
while completing initial configuration and setting supported password protection;
put any externally reachable deployment behind an authenticated reverse proxy,
VPN, or tunnel. First startup downloads Ookla and LibreSpeed clients over
outbound HTTPS, so DNS, GitHub, or speed-test download failures can prevent
initialization. Scheduled tests consume WAN bandwidth; choose cron frequency
deliberately. Persistent MySpeed data includes speed history, password state,
node configuration, and integration or webhook credentials; treat volume
backups and migrations as sensitive.

MySpeed drops all Linux capabilities except `NET_ADMIN` and `NET_RAW`, which
Ookla requires for interface-bound speed tests. These permit network
administration and raw packet operations; keep MySpeed trusted-LAN-only and do
not add broader capabilities.
