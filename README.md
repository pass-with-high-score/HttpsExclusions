# HttpsExclusions

Curated list of domains that should be excluded from HTTPS filtering by
[BlockAds](https://github.com/pass-with-high-score/blockads-android) and
similar tools.

## Why

When an ad-blocker MITMs HTTPS traffic, apps that pin certificates
(banking, payments, government, secure messaging) reject the proxy's
certificate and the user sees broken pages or login failures. The fix
is to *passthrough* (no decryption) for those hosts, letting the app
validate the real server cert directly.

This repo curates the domains that should always passthrough.

## Format

`exclusions/passthrough.txt` — one entry per line. Lines are matched as
DNS suffixes by the consumer; an entry like `vietcombank.com.vn` matches
the host itself plus any subdomain (`api.vietcombank.com.vn`,
`mobile.vietcombank.com.vn`, etc.). Empty lines and lines starting with
`#` or `//` are comments.

## Categories

The list is organised by category in comment blocks for human review.
Categories included:

- Banking — Vietnam, US, UK, EU, APAC
- Mobile money / digital wallets
- E-commerce
- Payment processors and card networks
- Government services
- Cloud and infrastructure (often pin certs in their own apps)
- Secure messaging
- Cryptocurrency exchanges
- Healthcare and insurance
- App store and platform owners

## Contributing

Open a pull request adding a domain plus a one-line comment explaining
the breakage you observed. We aim for *facts* — domains where pinning
demonstrably breaks under MITM — not opinions.

## License

GPL-3.0. Compatible with consumers also licensed GPL-3.0 (BlockAds).
