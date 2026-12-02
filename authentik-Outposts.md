Compose definitions: [`Apps/AuthentikProxy`](https://github.com/thundersquared/zima-store/tree/main/Apps/AuthentikProxy), [`Apps/AuthentikLDAP`](https://github.com/thundersquared/zima-store/tree/main/Apps/AuthentikLDAP), and [`Apps/AuthentikRAC`](https://github.com/thundersquared/zima-store/tree/main/Apps/AuthentikRAC). Each app's install tips cover creating the outpost in authentik.

The authentik outposts need an existing authentik server; the store does not
include one. Each reads its providers from that server with the token from
Applications, Outposts, View Deployment Info, keeps no state, and runs as the
image's unprivileged user with a read-only filesystem and every capability
dropped. The token lets anyone holding it act as the outpost, so treat it like
a password. Keep each outpost on the same authentik version as the server and
update them together. The proxy outpost's 9000 and 9443 match the authentik
server's own default ports; change the published ports when both run on one
host. Plain LDAP on 389 carries passwords unencrypted, so keep it on a trusted
LAN and prefer LDAPS on 636. The RAC outpost connects out to its endpoints, so
it reaches whatever the container network can reach.
