Compose definition: [`Apps/HomeAssistant`](https://github.com/thundersquared/zima-store/tree/main/Apps/HomeAssistant).

Home Assistant uses LinuxServer host networking for zeroconf/mDNS/UPnP and
Bluetooth discovery. Read-only `/run/dbus`, `NET_ADMIN`, and `NET_RAW` enable
Bluetooth when host BlueZ is configured; override the source path with
`HOME_ASSISTANT_DBUS_PATH` when needed. Host mode exposes port 8123 and any
configured Home Assistant listeners directly on the host, so keep it
trusted-LAN-only. Set `HOME_ASSISTANT_PUID` and `HOME_ASSISTANT_PGID` to the
IDs owning the config directory. USB, serial, and other device mappings remain
disabled by default.
