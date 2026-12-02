Compose definition: [`Apps/ESPHome`](https://github.com/thundersquared/zima-store/tree/main/Apps/ESPHome).

ESPHome runs in bridge mode on TCP 6052; keep it trusted-LAN-only. Bridge mode
blocks mDNS, so the dashboard cannot resolve `.local` device names or discover
new devices to adopt. Set `wifi: use_address:` (or `manual_ip:`) on every
device so status checks and over-the-air updates reach it by IP; switching to
host networking restores mDNS but exposes every dashboard listener directly on
the host. `ESPHOME_USERNAME` defaults to `admin` and `ESPHOME_PASSWORD` is
empty, which the dashboard rejects as a half-set pair, so it refuses to start
until a password is set. Clearing both turns login off; do not. The container
runs as root with every capability dropped except `DAC_OVERRIDE`; the ICMP
status sweep uses unprivileged ping sockets, which Docker enables in
bridge-mode containers, so it needs no `NET_RAW`. `/DATA/AppData/esphome` holds
`secrets.yaml` with Wi-Fi passwords and device API and OTA keys, plus the
PlatformIO toolchains downloaded on first build; treat backups as sensitive.
No USB or serial device is mapped, so flash new boards from another machine
or `https://web.esphome.io` and update them over the air afterwards.
