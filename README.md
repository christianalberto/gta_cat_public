<p align="center">
  <img src="assets/logo-banner.png" alt="GTA CAT"  width="720">
</p>

<p align="center"><em>GTA Cat · two-panel menu, stacked scroll, and a Web3 checkout</em></p>

<p align="center">
  <a href="https://www.gtacat.meme/"><img alt="Live site" src="https://img.shields.io/static/v1?label=Live&amp;message=gtacat.meme&amp;logo=vercel&amp;logoColor=white&amp;labelColor=111111&amp;color=ec4899"></a>
  <a href="https://github.com/sponsors/christianalberto?frequency=one-time&amp;sponsor=christianalberto"><img alt="Source unlock $150" src="https://img.shields.io/static/v1?label=Source%20unlock&amp;message=$150%20one-time&amp;logo=github&amp;logoColor=white&amp;color=ec4899"></a>
</p>

<p align="center">
  <strong>See the site →</strong> <a href="https://www.gtacat.meme/">https://www.gtacat.meme/</a>
</p>

> **This public repo is a showcase** — README, screenshots, and docs.
> **No application source** is included. The full source unlocks with a **$150** one-time sponsor (below).

Landing site for **GTA Cat**. Full-screen home, a desktop menu in two panels, the Catland cast, a gallery, a store, and a wallet connection on checkout. Languages: **en**, **es**, **pt**.

> Not financial advice. Legal text: [DISCLAIMER.md](DISCLAIMER.md).

<p align="center">
  <a href="https://nextjs.org/"><img alt="Next.js" src="https://img.shields.io/badge/Next.js-16-111111?style=flat&amp;logo=nextdotjs&amp;logoColor=white"></a>
  <a href="https://react.dev/"><img alt="React" src="https://img.shields.io/badge/React-19-111111?style=flat&amp;logo=react&amp;logoColor=61DAFB"></a>
  <a href="https://www.typescriptlang.org/"><img alt="TypeScript" src="https://img.shields.io/badge/TypeScript-5-111111?style=flat&amp;logo=typescript&amp;logoColor=3178C6"></a>
  <a href="https://gsap.com/"><img alt="GSAP" src="https://img.shields.io/badge/GSAP-ScrollTrigger-111111?style=flat&amp;logo=greensock&amp;logoColor=88CE02"></a>
  <a href="https://lenis.dev/"><img alt="Lenis" src="https://img.shields.io/badge/Lenis-smooth%20scroll-111111?style=flat"></a>
  <a href="https://wagmi.sh/"><img alt="wagmi" src="https://img.shields.io/badge/wagmi-111111?style=flat&amp;logo=wagmi&amp;logoColor=white"></a>
  <a href="https://viem.sh/"><img alt="viem" src="https://img.shields.io/badge/viem-111111?style=flat"></a>
  <a href="https://reown.com/"><img alt="Reown AppKit" src="https://img.shields.io/badge/Reown%20AppKit-111111?style=flat&amp;logo=walletconnect&amp;logoColor=3B99FC"></a>
</p>

<p align="center">
  <a href="DISCLAIMER.md"><img alt="Disclaimer" src="https://img.shields.io/badge/Disclaimer-read%20first-dc2626?style=flat"></a>
  <a href="LICENSE"><img alt="MIT License" src="https://img.shields.io/badge/License-MIT-ec4899?style=flat"></a>
</p>

---

## Desktop menu

On a wide viewport the menu is not a mobile list. It is a **full-screen panel in two columns**. The left column is the illustration (the VI crest, then the hovered item’s art). The right column is the navigation. It opens in 650 ms: the art from the left, the option column from the right. Each row fades in with a short delay. `Escape` closes the menu, or steps back one level when Characters is open. Page scroll is locked and focus stays inside the panel.

Open it from the header button (`Open navigation menu`).

<p align="center">
  <img src="assets/screens/menu-desktop.png" alt="GTA Cat desktop menu open" width="720">
</p>

<p align="center"><em>Desktop menu, root level.</em></p>

### Root options

| Option | What it does |
|--------|----------------|
| **Home** | Goes to `/`. Marked when you are already there. |
| **Characters ›** | Opens the next level. It does not navigate yet. |
| **The token** | Goes to `/the-token`. `/the-coin` redirects there. |
| **Store** | Goes to `/store`. |
| **Gallery** | Goes to `/media`. |

Two controls sit in the footer of the same panel. While one is open it replaces the option list:

| Control | Options |
|---------|---------|
| **Language** | English, Español, Português |
| **Motion** | High fidelity (animations, parallax, veils) or low fidelity (those effects off, for weaker devices) |

### Characters

Back returns to the root. Each name scrolls to that character on `/only-in-catland` (one long page; the slug only picks the section). Hovering a name swaps the left column to that cat’s art.

| Name | Section |
|------|---------|
| Gatson | `jason` |
| Miaucía | `lucia` |
| Calgato | `cal` |
| Bubbie | `boobie` |
| Dre'Purr | `drequan` |
| Real Meowz | `dimez` |
| Miaul | `raul` |
| Purran | `brian` |
| **Explore it all** | `/only-in-catland` from the top |

<p align="center">
  <img src="assets/screens/menu_cats1.png" alt="Characters submenu on desktop" width="720">
</p>

<p align="center">
  <img src="assets/screens/menu_cats3.png" alt="Characters submenu on desktop" width="720">
</p>

<p align="center"><em>Characters, same desktop panel.</em></p>

Below 900 px the left column hides and the menu becomes full screen. The options stay the same.

Gallery has no submenu. `/media` has its own tabs: **Featured**, **Clips**, **Shots**, **Art**.

---

## Effects

### Opening poster

The hero is a mosaic of shards, not one image. They start at opacity 0 and slightly scaled; the logo does too. GSAP waits until every image has `decode()`’d (8 second cap, so the screen does not stay black). Then shards, logo, bar, and chevron, in that order. On scroll, each shard has its own parallax (`y` and `scale`) from its depth, on a `ScrollTrigger` with `scrub`.

### Top strip

The fixed banner fades out after a short scroll and the header takes its place. Scroll back to the top and it returns.

### Stacked layers

Home is not one long normal scroll. `StackedSections` gives each block **100vh**, `position: sticky`, and a rising `z-index`. A dark veil goes from opacity 0 to 0.72 as the next layer enters (`scrub`). The last layer has no veil. Low fidelity does not register those `ScrollTrigger`s; the browser sticky stays.

In order: poster, closing band, store drop, featured clip, trailer row, the car scene, and the story band.

### Scroll-scrubbed video

The car scene is not an `<img>`. `ScrollmationPlayer` decodes the mp4 with **WebCodecs + mp4box** in a worker (Comlink) and paints a canvas from the scroll progress. Browsers without WebCodecs fall back to `<video>`. Scrubbing is the scroll. There is no play button for that scene.

### Loose parallax

Outside the video engine, `useParallax()` reads `data-speed` and `data-scale` (the story band background and cards) and moves them slower than the scroll.

### Smooth scroll

Lenis runs on the GSAP ticker, so smooth scroll and `ScrollTrigger` share one clock. The open menu sets `data-lenis-prevent` so the wheel does not move the page behind it.

### Menu motion

On top of the two-panel slide: rows stagger in, the Characters level slides forward and back, and the left art crossfades (with a slow sway) when a character is previewed. Low fidelity and `prefers-reduced-motion` cut those transitions.

---

## Web3 connection

The wallet is wired for the store checkout, not as a site-wide login. `WalletProvider` wraps the app: wagmi, TanStack Query, and Reown AppKit. AppKit is created once in the browser.

| Piece | Role |
|-------|------|
| **Reown AppKit** | WalletConnect modal. Dark theme. Email and social sign-in are off. |
| **wagmi** | Account, chain, contract reads and writes |
| **viem** | Address checks and token unit conversion |
| **BNB Chain** | The only network. Chain id `56`. |

What the pay step does:

1. **Connect** opens the AppKit modal (`Connect`). This only works when `NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID` is set. In the Reown dashboard, allow `localhost` and the production domain. Without the id the button stays disabled.
2. If the wallet is on another chain, the button switches it to **BNB Chain**.
3. The client reads the ERC-20 `decimals` and `balanceOf` for the connected address.
4. **Pay** sends `transfer` to `NEXT_PUBLIC_MERCH_WALLET` and waits for the receipt.
5. A rejected signature, missing gas, or an empty balance each get their own message.
6. **Disconnect** drops the session.

<p align="center">
  <img src="assets/screens/black.png" alt="Store" width="720">
</p>

<p align="center">
  <img src="assets/screens/store.png" alt="Store" width="720">
</p>

<p align="center">
  <img src="assets/screens/web3.png" alt="Web3" width="720">
</p>

<p align="center">
  <a href="https://wagmi.sh/"><img alt="wagmi docs" src="https://img.shields.io/badge/wagmi-docs-111111?style=flat&amp;logo=wagmi&amp;logoColor=white"></a>
  <a href="https://viem.sh/"><img alt="viem docs" src="https://img.shields.io/badge/viem-docs-111111?style=flat"></a>
  <a href="https://docs.reown.com/appkit/overview"><img alt="Reown AppKit docs" src="https://img.shields.io/badge/Reown%20AppKit-docs-111111?style=flat&amp;logo=walletconnect&amp;logoColor=3B99FC"></a>
</p>

---

## Technology

| Piece | Use |
|-------|-----|
| **Next.js 16** | App Router, routes, and the production build |
| **React 19** | UI |
| **TypeScript** | Content, menu, and scene types |
| **CSS Modules** | Styles per component |
| **GSAP** and `@gsap/react` | Hero timelines, veils, parallax, ScrollTrigger |
| **Lenis** | Smooth scroll on the GSAP ticker |
| **WebCodecs, mp4box, Comlink** | Video engine in a worker, with a `<video>` fallback |
| **wagmi, viem, Reown AppKit** | Wallet connection on checkout |
| **pnpm** | Package manager |

Dev and `start` both listen on port **3010**.

---

## Pages

| Route | Page |
|-------|------|
| `/` | Home |
| `/only-in-catland` | Cast and places. Character slugs scroll to that section |
| `/the-token` | Linked from the menu. `/the-coin` redirects here |
| `/store`, `/store/checkout` | Store and checkout (wallet pay) |
| `/media`, `/media/videos`, `/media/screenshots`, `/media/artwork-wallpapers` | Gallery and its tabs |
| `/an-extended-look`, `/trailer-1`, `/trailer-2` | Video pages |

<p align="center">
  <img src="assets/screens/home.png" alt="GTA Cat home" width="720">
</p>

<p align="center"><em>Home.</em></p>

<p align="center">
  <img src="assets/screens/only-in-catland.png" alt="Only in Catland" width="720">
</p>

<p align="center"><em>Only in Catland.</em></p>

<p align="center">
  <img src="assets/screens/media.png" alt="Gallery" width="720">
</p>

<p align="center"><em>Gallery, Featured tab.</em></p>

---

## Environment variables

Put these in `.env`. Names that start with `NEXT_PUBLIC_` are sent to the browser. `GOOGLE_SHEETS_SECRET` is not: only the order route on the server reads it.

```env
NEXT_PUBLIC_SITE_URL=https://www.gtacat.meme
NEXT_PUBLIC_CHAIN_ID=56
NEXT_PUBLIC_TOKEN_CONTRACT=
NEXT_PUBLIC_MERCH_WALLET=
NEXT_PUBLIC_GTACAT_USD=
NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID=
NEXT_PUBLIC_VIDEO_CACHE_KEY=

GOOGLE_SHEETS_WEBHOOK=
GOOGLE_SHEETS_SECRET=
```

| Variable | What it does |
|----------|----------------|
| `NEXT_PUBLIC_SITE_URL` | Canonical URL. Also the URL AppKit reports to WalletConnect. |
| `NEXT_PUBLIC_CHAIN_ID` | Checkout chain. `56` is BNB Chain. |
| `NEXT_PUBLIC_TOKEN_CONTRACT` | ERC-20 the checkout reads and transfers. |
| `NEXT_PUBLIC_MERCH_WALLET` | Address that receives the store payment. |
| `NEXT_PUBLIC_GTACAT_USD` | Fallback USD price when the live quote does not answer. |
| `NEXT_PUBLIC_WALLETCONNECT_PROJECT_ID` | Reown project id. Without it the wallet cannot connect. Allow `localhost` and the production domain. |
| `NEXT_PUBLIC_VIDEO_CACHE_KEY` | Cache API version for the mp4 files. Empty, `off`, `0`, or `false` turns it off. Any other string is the version: bump it when you replace clips. |
| `GOOGLE_SHEETS_WEBHOOK` | Apps Script web app (`…/exec`) that receives orders. The reference script ships in the private repo. |
| `GOOGLE_SHEETS_SECRET` | Shared secret for that script. Do not commit it. |

---

## Source unlock

This repo does **not** include the Next.js app, the locales, the video engine, the menu, or the wallet wiring.

The private source unlocks with a **one-time $150** sponsor (not a subscription):

1. Open [github.com/sponsors/christianalberto](https://github.com/sponsors/christianalberto?frequency=one-time&sponsor=christianalberto)
2. Choose the **$150** one-time tier
3. After payment you receive the private repo URL

```bash
git clone <the-private-repo-url>
cd gta_cat
pnpm install
```

```bash
# development
pnpm dev

# production build
pnpm build
pnpm start
```

Open [http://localhost:3010](http://localhost:3010).

---

## Author

**Christian Alberto** — [github.com/christianalberto](https://github.com/christianalberto)

- Live site: [gtacat.meme](https://www.gtacat.meme/)
- This showcase: [github.com/christianalberto/gta_cat_public](https://github.com/christianalberto/gta_cat_public)
- Sponsor ($150, source unlock): [github.com/sponsors/christianalberto](https://github.com/sponsors/christianalberto?frequency=one-time&sponsor=christianalberto)

---

## License

MIT covers **this** public repo (the README, docs, and assets here).
The application source is shared only after the sponsor payment, under the terms that come with that access.

Legal text: [DISCLAIMER.md](DISCLAIMER.md).
