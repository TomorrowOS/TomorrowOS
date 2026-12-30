<h1 align="center">TomorrowOS</h1>

<p align="center">
  <strong>The open-source foundation for digital signage software.</strong><br />
  Build a new CMS, connect an existing product, or ship a custom signage experience across supported screen platforms.
</p>

<p align="center">
  <picture>
    <source
      media="(min-width: 768px)"
      srcset="https://github.com/user-attachments/assets/2aedacdd-22f0-4658-b842-0d6e9c37de8a"
    />
    <img
      src="https://github.com/user-attachments/assets/3ed9c530-3814-4715-8d4a-6da66e65e091"
      alt="TomorrowOS connects your app or CMS to Samsung Tizen, BrightSign and Windows."
      width="650"
    />
  </picture>
</p>

<p align="center">
  <a href="https://tomorrowos.org/about">About</a> ·
  <a href="./docs/guides/beginners-guide.md">Documentation</a> ·
  <a href="./docs/guides/beginners-guide.md">Quickstart</a> ·
  <a href="https://github.com/tomorrowos/tomorrowos/discussions">Discussions</a>
</p>

<p align="center">
  <a href="https://www.npmjs.com/package/@tomorrowos/sdk"><img src="https://img.shields.io/npm/v/@tomorrowos/sdk?color=BD4E32&label=%40tomorrowos%2Fsdk" alt="npm version" /></a>
  <a href="./LICENSE"><img src="https://img.shields.io/badge/license-Apache%202.0-141311" alt="Apache 2.0" /></a>
  <a href="https://github.com/tomorrowos/tomorrowos/discussions"><img src="https://img.shields.io/badge/discussions-join-5D554D" alt="Discussions" /></a>
</p>

---

Every digital signage product needs the same underlying capabilities: device communication, content delivery, reliable playback, offline operation and support for different screen platforms.

TomorrowOS brings those capabilities into one open-source foundation, with a server-side SDK and on-device runtime designed to work across supported environments.

You build the product, workflows and customer experience while TomorrowOS provides and improves the shared infrastructure underneath.

**You own what you build.** Apache 2.0, no seat licences, no revenue share, no requirement to open-source your own CMS.

## What it handles

- **Device pairing and communication** — activate a screen, keep it connected 
- **Content and playlist management** — upload, assets, scheduling
- **Playback policies** — what plays, when, under what conditions
- **Commands and events** — reboot, screenshot, runtime telemetry back
- **Offline playback and recovery** — content running when the network doesn't
- **Platform-specific runtime behaviour** — the vendor quirks, absorbed
- **Screen and player integrations** — one API surface across supported hardware

## Requirements

| | |
| --- | --- |
| Node.js | **20** or newer |
| npm | 10 or newer (or a compatible client) |

The CMS SDK and generated starters require Node 20+ (`better-sqlite3`, `@vercel/blob`, and the starter `engines` field).

## Quickstart

Scaffold a CMS, install dependencies, and start the local server:

```bash
npx @tomorrowos/sdk@latest init my-cms
cd my-cms
npm install
npm run dev
```

This starts a local TomorrowOS CMS server and Control Panel. To connect a physical screen, deploy the CMS to a reachable HTTPS address, install a supported TomorrowOS player, and pair it using the six-character code shown on screen.

Everything after that — playlists, policies, scheduling, multi-tenancy — builds on the same foundation: **your CMS server**, **a paired player**, and **content pushed to the device**.

## Connect your first screen

Your CMS must be reachable from the panel (public HTTPS in production, or a LAN IP / tunnel for lab tests — never `localhost` on the screen).

### Samsung Tizen (6.5 and 7.0)

1. On the display, open **App Management** and install via **Custom App** URL:

   ```txt
   https://tmr.sh/tizen
   ```

   Or download the player from Control Panel → **Download Players → Samsung** and install via USB.
2. Choose orientation, then enter your **CMS URL** on the on-device setup screen.
3. Enter the **six-character** pairing code in the Control Panel → **Pair**.

### BrightSign (Series 3-6)

1. Download the player zip from Control Panel → **Download Players → BrightSign** (CMS URL is filled into `config.js`),  
   or from `https://tmr.sh/app/brightsign/brightsign_package.zip` and set `cmsEndpoint` yourself.
2. Unzip and copy the **contents** to the SD card root (`autorun.brs`, `config.js`, and player files).
3. Confirm `orientation`, insert the card, power-cycle, then pair with the **six-character** code.

## How it works

```
┌───────────────────────────────────────────────────────────┐
│  Your product                                             │
│  CMS · App · Workflow · Data                              │
└─────────────────────────────┬─────────────────────────────┘
                              │
┌─────────────────────────────▼─────────────────────────────┐
│  TomorrowOS Server SDK and APIs                           │
│  Devices · Content · Policies · Commands                  │
└─────────────────────────────┬─────────────────────────────┘
                              │
┌─────────────────────────────▼─────────────────────────────┐
│  Platform Host                                            │
│  Samsung Tizen · Windows 11 Pro x64 · Android (NovaStar)  │
│  Native APIs · Storage · Watchdog · Installer             │
└─────────────────────────────┬─────────────────────────────┘
                              │ loads
┌─────────────────────────────▼─────────────────────────────┐
│  TomorrowOS Application Runtime                           │
│  App loading · Manifest · Updates · Recovery              │
└─────────────────────────────┬─────────────────────────────┘
                              │ opens
┌─────────────────────────────▼─────────────────────────────┐
│  Built-in Player  or  Third-party Application             │
│  Playback · Offline cache · CMS / custom workflows        │
└─────────────────────────────┬─────────────────────────────┘
                              │
┌─────────────────────────────▼─────────────────────────────┐
│  Device hardware                                          │
└───────────────────────────────────────────────────────────┘
```

> **Note on BrightSign:** BrightSign currently ships using the standalone Player architecture (without the Host + Runtime layer). Host + Runtime support for BrightSign is in development.

Your application decides **what** should happen. TomorrowOS handles **how** it happens across every supported screen environment.

The Host, Runtime, and Player follow stable contracts: as long as a platform implements them, your CMS or signage application doesn't change when you add hardware.

## Supported platforms

Support is version-specific and only listed here once it's confirmed on real hardware.

<!-- PLATFORM_COMPATIBILITY_START -->
| Platform | Versions | Status |
| --- | --- | --- |
| Samsung Tizen | Tizen 6.5 and 7.0 | Supported |
| BrightSign | Series 3–6 | Supported |
| Windows | Windows 11 Pro x64 | Supported |
| Android (NovaStar) | Android 14 | In validation |
| LG webOS | — | Planned |
<!-- PLATFORM_COMPATIBILITY_END -->

## What you can build

TomorrowOS is unopinionated about your product as we are purely the foundation for you to build on.

| Use case | Example |
| --- | --- |
| **Digital signage CMS** | A complete signage platform sold under your own brand |
| **Menu boards** | QSR, cafés, drive-thru and hospitality |
| **Directory & wayfinding** | Office towers, hospitals, campuses and venues |
| **Retail media networks** | Manage and deliver advertising across physical locations |
| **Internal communications** | Workplace updates, production dashboards and operational messaging |
| **Embedded signage** | Add screen and device management to an existing software product |

You keep your source, your branding and your customer relationships. TomorrowOS is invisible on deployed screens by default.

## Documentation

| | |
| --- | --- |
| [Getting started](./docs/guides/beginners-guide.md) | Install, pair your first screen |
| [SDK and APIs](./docs/api/overview.md) | Full server-side reference |
| [Platform support](./docs/testing/certification.md) | Version matrix and known quirks |
| [Deployment](./docs/guides/developer-guide.md) | Self-hosting and production notes |
| [Roadmap](./ROADMAP.md) | What's next |
| [Changelog](./CHANGELOG.mdx) | What changed |

## Community and support

Built by digital signage people, for digital signage people. If you’ve ever spent hours debugging a black screen on a system-on-chip display, you’re among people who understand.

- [**Discussions**](https://github.com/tomorrowos/tomorrowos/discussions) — questions, ideas, platform war stories
- [**GitHub Issues**](https://github.com/tomorrowos/tomorrowos/issues) — bugs and feature requests
- [**Contributing**](./CONTRIBUTING.mdx) — how to get a PR merged
- [**Code of Conduct**](./CODE_OF_CONDUCT.md) — community standards
- [**Governance**](./GOVERNANCE.md) — how decisions get made
- [**Security**](./SECURITY.md) — report a vulnerability privately

**Build your own product while improving the foundation for everyone.** Every team can create and own its own CMS, while fixes for Tizen quirks, playback bugs and device behaviour strengthen the shared infrastructure beneath the entire ecosystem.

The community contributes while maintainers protect the quality, stability and direction of the core.

## Project status

TomorrowOS is an actively developed open-source digital signage foundation.

**Current releases**

| Component | Version | Status |
| --- | --- | --- |
| Server SDK | 1.2.8 | Released |
| Application Runtime | 1.2.7 | Released |
| Host + Player — Samsung Tizen | 1.2.0 | Supported |
| Host + Player — Windows | 1.2.0 | Supported |
| Player — BrightSign | 1.0.0 | Supported (standalone; Host + Runtime in development) |
| Host + Player — Android (NovaStar) | — | In validation |
| LG webOS | — | Planned |

Platform support is model- and firmware-dependent. Check the compatibility documentation before production deployment.

The SDK, Hosts, Application Runtime, and Players have separate development lifecycles. APIs and capabilities may continue to evolve.

We welcome developers, CMS providers, hardware manufacturers and integrators to help shape the project.

Read the [changelog](./CHANGELOG.mdx) before deploying to production, and pin your version.

## License

TomorrowOS is available under the [Apache License 2.0](./LICENSE).

You may build commercial products on it, modify the source, self-host it, and keep your own application entirely proprietary, subject to the licence terms.

The TomorrowOS name, logo, and trademarks are **not** licensed under Apache 2.0. See [TRADEMARK.md](./TRADEMARK.md) and [NOTICE](./NOTICE).

---

<p align="center">
  <sub>TomorrowOS — Open-source digital signage foundation.</sub>
</p>
