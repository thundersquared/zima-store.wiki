Compose definition: [`Apps/CUPS`](https://github.com/thundersquared/zima-store/tree/main/Apps/CUPS).

CUPS uses `ghcr.io/thundersquared/cups-pantum`, which bundles the Pantum
1.1.186 driver (P2500W and related models) on Ubuntu 26.04 LTS. That image
publishes only a moving `main` tag, so the store assigns a counter version. Remote
administration and printer sharing are enabled, so anyone on the LAN can print,
and the `admin` account can add, change, or delete printers. `ADMIN_PASSWORD`
must be set or the container refuses to start. CUPS asks remote clients to
switch to TLS before it accepts credentials, but it still accepts the admin
password over plain HTTP, so keep TCP 631 on a trusted LAN. Bridge mode blocks
Bonjour, so add printers by URI (for example `socket://PRINTER_IP:9100`) and
add the shared queue on clients as `ipp://ZIMAOS_IP:631/printers/QUEUE`. The
container keeps only the capabilities cupsd needs to bind port 631, switch to
the `lp` user for filters, and manage its spool and configuration files.
