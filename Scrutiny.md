Compose definition: [`Apps/Scrutiny`](https://github.com/thundersquared/zima-store/tree/main/Apps/Scrutiny).

Scrutiny uses the omnibus image so the web dashboard, the S.M.A.R.T. collector,
and InfluxDB run in one container. The dashboard has no authentication, so keep
TCP 8080 on a trusted LAN. InfluxDB port 8086 is not published. Only `/dev/sda`
is passed through by default, with `SYS_RAWIO` for S.M.A.R.T. access and a
read-only `/run/udev`; edit the device list to match the host's disks before
installing, since a missing device prevents the container from starting. NVMe
drives need the controller device (`/dev/nvme0`) plus `SYS_ADMIN`, which grants
broad host administration rights and stays opt-in. The collector runs once at
startup and then on `COLLECTOR_CRON_SCHEDULE` (daily at midnight by default).
The InfluxDB volume stores an admin token; treat backups as sensitive.
