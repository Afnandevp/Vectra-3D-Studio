<div align="center">

<!-- Upload your minimalist Vectra banner to public/banner.png (or replace with a direct image URL) -->
<img src="./public/banner.png" alt="Vectra 3D Studio Banner" width="100%" />

<br />
<br />

# VECTRA 3D STUDIO

**The Browser-Native 3D Spatial Engine**

Transform flat 2D SVGs into studio-grade, animated 3D assets in seconds—directly in your browser with zero desktop software required.

<p align="center">
  <a href="https://vectra3d-studio.vercel.app/">
    <img src="https://img.shields.io/badge/LIVE_APP-vectra3d--studio.vercel.app-0A0A0A?style=for-the-badge&logo=vercel&logoColor=white" alt="Live App" />
  </a>
  <a href="https://testnet.vibevibe.fun/token/0x42508d8BC9A91da1352B597572Ee4571283Dc03e">
    <img src="https://img.shields.io/badge/$VCT_TOKEN-Vibe_Testnet-0A0A0A?style=for-the-badge&logo=ethereum&logoColor=white" alt="$VCT Token" />
  </a>
  <a href="./LICENSE">
    <img src="https://img.shields.io/badge/LICENSE-MIT-0A0A0A?style=for-the-badge" alt="MIT License" />
  </a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/React-18+-111111?style=flat-square&logo=react&logoColor=white" alt="React" />
  <img src="https://img.shields.io/badge/TypeScript-5.x-111111?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript" />
  <img src="https://img.shields.io/badge/Three.js-R3F-111111?style=flat-square&logo=threedotjs&logoColor=white" alt="Three.js" />
  <img src="https://img.shields.io/badge/Thirdweb-v5-111111?style=flat-square&logo=thirdweb&logoColor=white" alt="Thirdweb" />
  <img src="https://img.shields.io/badge/Wagmi-v2-111111?style=flat-square&logo=wagmi&logoColor=white" alt="Wagmi" />
</p>

</div>

---

## Overview

Web3 culture runs on visual identity, yet producing studio-grade 3D motion graphics traditionally requires heavy local hardware and complex desktop tools like Blender or Cinema 4D.

**Vectra 3D Studio** brings a real-time WebGL rendering pipeline directly into the browser. Creators, founders, and communities can drop any 2D SVG onto the canvas, tune geometry and PBR materials in real time, and export production-ready 3D assets.

Instead of recurring SaaS subscriptions, Vectra introduces a **Multi-Chain Cryptographic Export Gate**—turning ecosystem tokens and NFTs into functional software licenses.

---

## Key Features

- **Real-Time SVG-to-3D Extrusion Engine** — Upload any 2D vector (`.svg`) or test built-in geometry presets (`Nova Star`, `Apex Monogram`, `Prism Diamond`) with live controls for extrusion depth, bevel curvature, and Bezier curve smoothness.
- **Studio PBR Materials & HDRI Lighting** — One-click material presets including **Liquid Chrome**, **Cyber 24K Gold**, **Obsidian Noir**, **Rose Platinum**, **Emerald Core**, and **Matte Ceramic**, complete with metalness/roughness tuning and dynamic HDRI reflections.
- **Frictionless Web3 Onboarding** — Integrated **Thirdweb v5 In-App Wallets** enable passwordless login via Email, Google, Apple, or standard injected wallets (MetaMask) with one-click address copying.
- **Multi-Chain Token-Gated Export Suite** — Simultaneous `useReadContracts` multicalls via Wagmi verify asset ownership across **Robinhood Chain Testnet (Vibe)**, **Monad**, and **Base** to unlock premium exports:
  - Raw 3D Mesh (`.GLB`)
  - 60 FPS Seamless Looping Video (`.MP4`)
  - Transparent Background Animation (`.GIF`)

---

## Utility & Export Gate

The 3D workspace is completely open to explore without connecting a wallet. Connecting a wallet holding **any** of the following ecosystem assets unlocks the full export pipeline:

| Asset | Ecosystem / Network | Utility |
| :--- | :--- | :--- |
| **`$VCT`** (Vectra) | Vibe Testnet (Robinhood Chain) | Unlocks full `.GLB`, `MP4`, and `GIF` export suite |
| **`$SPARK`** | Vibe Testnet (Robinhood Chain) | Unlocks full `.GLB`, `MP4`, and `GIF` export suite |
| **Robinhood Stock Tokens** | Robinhood Chain Testnet | Unlocks full `.GLB`, `MP4`, and `GIF` export suite |
| **`$CHOG` & Chog NFTs** | Monad / Base | Unlocks full `.GLB`, `MP4`, and `GIF` export suite |

> **`$VCT` Contract / Launchpad:** [View on Vibe Testnet](https://testnet.vibevibe.fun/token/0x42508d8BC9A91da1352B597572Ee4571283Dc03e)

---

## Tech Stack

| Layer | Technologies |
| :--- | :--- |
| **Frontend** | React, TypeScript, Vite, Tailwind CSS |
| **3D Graphics & Rendering** | Three.js, React Three Fiber (R3F), Drei |
| **Wallet Authentication** | Thirdweb v5 SDK (In-App Embedded Wallets & Injected Wallets) |
| **On-Chain Verification** | Wagmi v2, Viem, TanStack React Query |
| **Deployment** | Vercel |

---

## Getting Started

### Prerequisites

- **Node.js** `v18+`
- **npm** or **pnpm**
- A free [Thirdweb Client ID](https://thirdweb.com/dashboard)

### Local Installation

1. **Clone the repository**
   ```bash
   git clone [https://github.com/Afnandevp/Vectra-3D-Studio.git](https://github.com/Afnandevp/Vectra-3D-Studio.git)
   cd Vectra-3D-Studio
   ```

2. **Install dependencies**
   ```bash
   npm install
   ```

3. **Configure environment variables**
   Create a `.env` file in the project root and add your Thirdweb Client ID:
   ```env
   VITE_THIRDWEB_CLIENT_ID=your_thirdweb_client_id_here
   ```

4. **Start the development server**
   ```bash
   npm run dev
   ```

5. **Build for production**
   ```bash
   npm run build
   ```

---

## Usage Workflow

1. **Upload or Select:** Click **Upload SVG** in the top-left panel or pick a preset (`Nova Star`, `Apex Monogram`, `Prism Diamond`).
2. **Sculpt & Style:** Adjust **Depth**, **Rounded Edge**, **Curve Smoothness**, and **Material Presets** in the sidebar. Orbit (`Left Click`), pan (`Right Click`), and zoom (`Scroll`) to inspect the mesh.
3. **Authenticate:** Click **Connect Wallet** in the top-right bar to sign in with Email, Google, Apple, or MetaMask.
4. **Export:** Once your balance of `$VCT`, `$SPARK`, `$CHOG`, Chog NFTs, or Robinhood stock tokens is verified, export your `.GLB`, `MP4`, or transparent `GIF`.

---

## Links

- **Live Application:** [vectra3d-studio.vercel.app](https://vectra3d-studio.vercel.app/)
- **$VCT Token:** [testnet.vibevibe.fun](https://testnet.vibevibe.fun/token/0x42508d8BC9A91da1352B597572Ee4571283Dc03e)
- **Repository:** [github.com/Afnandevp/Vectra-3D-Studio](https://github.com/Afnandevp/Vectra-3D-Studio)

---

## License

Distributed under the **MIT License**. See [`LICENSE`](./LICENSE) for more information.
