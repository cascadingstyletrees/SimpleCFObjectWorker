# Request Inspector

**Live:** [cf.gorkan.com](https://cf.gorkan.com/)

A Cloudflare Worker that shows a request from both sides at once: what Cloudflare's edge sees about the connection (TLS, JA3/JA4, JA4 signals, bot score, JS detection, geo and network metadata), next to what client-side fingerprinting code can collect from the same browser (FingerprintJS, ThumbmarkJS, ClientJS, canvas, WebGL, audio, fonts, UA Client Hints).

I built it as a working bench for bot-detection and fingerprinting work. Putting the two views side by side makes it quick to see how a given browser, automation framework, proxy or anti-detect tool looks to the network layer versus to JavaScript, and where those two stories disagree.

| Edge view (`request.cf` → `botManagement`) | Client view (in-browser fingerprinting) |
| --- | --- |
| ![Bot Management fields: score, JA3 hash, JA4, JA4 signals, JS detection](docs/edge-bot-signals.png) | ![Client fingerprint card: hardware, UA-CH, audio, fonts, canvas, WebGL and library hashes](docs/client-fingerprint.png) |

<sub>Screenshots from the live site in desktop Chrome. Location, IP, cookies and device-unique hashes are redacted.</sub>

## What it shows

### Server side: what Cloudflare sees

The dashboard renders the full `request.cf` object, flattened so nested fields are readable, plus the raw request headers. Depending on the zone's plan and features, that includes:

- **TLS and transport:** protocol (HTTP/2, HTTP/3), TLS version and cipher, client TCP/QUIC RTT, request priority, and the order of header names as received.
- **Bot Management:** bot score, verified-bot flag, `jsDetection.passed`, corporate-proxy flag, static-resource flag, `ja3Hash`, `ja4`, and the `ja4Signals` aggregates (request/IP quantiles and ranks, browser and heuristic ratios, H2/H3 ratio, cache ratio over the last hour).
- **Network and geo:** colo, ASN and AS organization, country, region, city, timezone.
- **mTLS:** `tlsClientAuth` fields when a client certificate is presented.

The `botManagement` fields only exist on zones with Bot Management enabled. On other zones the Worker still runs and simply shows whatever `request.cf` contains.

### Client side: what JavaScript can collect

All of this runs in the visitor's browser after the page loads:

| Signal | How it's collected |
| --- | --- |
| Screen, color depth, timezone, language, platform, cores, memory, touch | Standard `screen` / `navigator` / `Intl` APIs |
| UA Client Hints | `navigator.userAgentData` brands, platform and mobile flag (the high-entropy `Sec-CH-UA-*` headers show up in the headers card) |
| AudioContext | `OfflineAudioContext` render, hashed |
| Fonts | Canvas text-width probing against a font list, hashed |
| Media capability | `mediaDevices` enumeration, permission state and supported constraints |
| Canvas | 2D canvas render, SHA-256 of the data URL |
| WebGL | Unmasked vendor and renderer |
| FingerprintJS | Open-source FingerprintJS v4 `visitorId` |
| ThumbmarkJS | ThumbmarkJS fingerprint |
| ClientJS | ClientJS browser/OS/device and fingerprint |
| FingerprintX | A local SHA-256 over a fixed set of navigator and screen attributes, including `navigator.webdriver` |

Each library result has a collapsible raw-data panel so you can see exactly which components went into the hash. Each collector runs with a timeout and libraries load from public CDNs (ClientJS has a fallback CDN), so one slow or blocked CDN doesn't break the rest of the page.

The Worker has no storage bindings and doesn't log or persist anything. Client-side results are computed and displayed in the browser and are not sent back to the Worker.

## Endpoints

| Route | Returns |
| --- | --- |
| `GET /` | The dashboard (server-rendered HTML with Hono JSX) |
| `GET /json` | `request.cf` plus `requestHeaders`, `url` and `method` as JSON, for scripts and non-browser clients |
| `GET /headers` | Request headers as JSON |
| `GET /ip` | Client IP (`CF-Connecting-IP`) as plain text |
| `GET /user-agent` | The `User-Agent` header as plain text |
| `ANY /status/:code` | A response with the given status code (100–599) |
| `ANY /delay/:ms` | A response after waiting `ms` milliseconds |

`/json` is the quickest way to compare clients from the command line, for example a real browser against `curl`, a headless browser, or an HTTP library with a spoofed user agent.

> The live site sits behind Cloudflare's bot protection, so non-browser clients may get a challenge instead of a response. Deploy your own copy to experiment freely.

## Stack

- [Cloudflare Workers](https://developers.cloudflare.com/workers/) with [Hono](https://hono.dev/) for routing and server-side JSX rendering
- TypeScript, Tailwind CSS (built at dev/test time and inlined into the Worker), [Muuri](https://muuri.dev/) for the draggable card layout, light/dark/system themes
- [Vitest](https://vitest.dev/) with `@cloudflare/vitest-pool-workers`, covering the routes, HTML escaping of header values (XSS), and the `request.cf` flattening logic

## Run it yourself

```shell
git clone https://github.com/cascadingstyletrees/SimpleCFObjectWorker.git
cd SimpleCFObjectWorker
npm install

npm run dev      # builds CSS, starts wrangler dev
npm test         # builds CSS, runs the Vitest suite
npm run build:css && npx wrangler deploy
```

In local `wrangler dev`, `request.cf` is a mock, so the edge fields are only realistic once the Worker is deployed behind a real Cloudflare zone. To see the Bot Management fields, the zone needs Bot Management enabled.

## Project layout

```
src/index.ts          Routes (Hono app)
src/view.tsx          Dashboard markup and the client-side fingerprinting script
src/utils.ts          Iterative object flattener for request.cf
src/*.test.ts(x)      Vitest suites
scripts/wrap-css.js   Wraps built Tailwind CSS into a TS module the Worker can serve
```

## License

MIT. See [LICENSE](LICENSE).
