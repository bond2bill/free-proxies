# proxycheck.app — Free Proxy List (auto-updated)

This repository mirrors the live, verified proxy pool from [proxycheck.app](https://proxycheck.app).
It is regenerated automatically from the current served pool; every file is
overwritten on each cycle and the git history is kept to a single commit.

- **Generated at:** 2026-12-10T07:17:01Z (UTC)
- **Source:** https://proxycheck.app
- **License:** [CC0 1.0 Universal](./LICENSE) (public-domain dedication)

## Files

| File | Contents |
| --- | --- |
| `proxies.txt` | Every live proxy as a client dial URL, one per line. |
| `http.txt`, `https.txt`, `socks4.txt`, `socks5.txt` | Per-protocol subsets of `proxies.txt`. |
| `proxies.json` | The same pool with counts and per-proxy metadata. |

Each line is the exact URL a client dials. Proxies labelled `https` are HTTP
proxies that tunnel HTTPS traffic via `CONNECT`, so they are published as
`http://…`, identical to what the API's `/v1/public-proxies/export` serves.

## Links

- Website: https://proxycheck.app
- API docs: https://proxycheck.app/docs/api
- Machine-readable overview: https://proxycheck.app/llms.txt
- Free proxies by country: https://proxycheck.app/free-proxies/

## License

To the extent possible under law, proxycheck.app has waived all copyright and
related or neighboring rights to this proxy list. See `LICENSE` (CC0 1.0).
http://66.252.54.34:80
