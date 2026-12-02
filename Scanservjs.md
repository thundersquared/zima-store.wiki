Compose definition: [`Apps/Scanservjs`](https://github.com/thundersquared/zima-store/tree/main/Apps/Scanservjs). Scans can feed [[Papra]].

scanservjs has no authentication, so keep TCP 8088 on a trusted LAN. It keeps
no state besides the scans in `/DATA/Media/Scans`, which it writes as root with
only `DAC_OVERRIDE` retained so it can write into a directory owned by another
user. The whole host USB bus (`/dev/bus/usb`) is passed through for USB
scanners such as the CanoScan LiDE series. That grants raw access to every USB
device on the host, so it is a documented hardware exception; narrow it to the
scanner's `/dev/bus/usb/BUS/DEVICE` node if its address is stable. Device nodes
created after the container starts are not visible until it restarts, so plug
the scanner in first. Network scanners are not configured. OCR bundles Tesseract
data for ces, chi_sim, deu, eng, fra, ita, nld, pol, por, rus, spa, and tur;
`OCR_LANG` takes Tesseract codes such as `deu+eng`, and any other language (for
example `ron`) needs its `.traineddata` file bind-mounted into
`/usr/share/tesseract-ocr/5/tessdata` first, or OCR scans fail.
