# Xtream Codes — Server Analyzer & M3U Exporter

A single-file, zero-dependency web tool that tests Xtream Codes
servers and exports your playlist as .m3u. It runs entirely in your
browser, so there is no backend and nothing to install.

## Features
- Scan multiple host URLs at once (one per line)
- Reachability check and authentication test
- Account summary: status, expiration date, active/max connections
- Content counts: live channels, movies (VOD), TV series
- Export .m3u with tvg-name, tvg-logo and group-title metadata
- Optional auto-download after scan
- Optional CORS proxy support (`{url}` placeholder)
- Live colour-coded log console, light/dark theme

## Usage
1. Open `index.html` (or the GitHub Pages link).
2. Enter your username, password and host URL(s).
3. Click **Run diagnostics & scan**.
4. Click **Export playlist (.m3u)**.

## CORS note
Browsers may block requests to IPTV servers. If so, set a CORS proxy,
e.g. `https://my-proxy.example/?url={url}`. Credentials are sent only
to the hosts you enter and to the proxy, if you set one.

## Privacy
No data is stored or sent anywhere except the servers you enter.

## Disclaimer
For use with services you are legally subscribed to. The author
provides no content, servers or playlists and is not affiliated with
any IPTV provider.

## License
MIT
