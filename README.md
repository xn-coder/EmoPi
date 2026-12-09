<p align="center"><img src="https://capsule-render.vercel.app/api?type=waving&color=0:1e3a8a,100:0ea5e9&height=180&section=header&text=EmoPi&fontSize=42&fontColor=ffffff&animation=fadeIn" alt="EmoPi Banner" /></p>

<p align="center">
  <a href="https://github.com/xn-coder/EmoPi/stargazers"><img src="https://img.shields.io/github/stars/xn-coder/EmoPi?style=for-the-badge" alt="GitHub Stars" /></a>
  <a href="https://github.com/xn-coder/EmoPi/network/members"><img src="https://img.shields.io/github/forks/xn-coder/EmoPi?style=for-the-badge" alt="GitHub Forks" /></a>
  <img src="https://img.shields.io/github/last-commit/xn-coder/EmoPi?style=for-the-badge" alt="Last Commit" />
  <img src="https://img.shields.io/github/languages/top/xn-coder/EmoPi?style=for-the-badge" alt="Top Language" />
  <img src="https://img.shields.io/github/languages/xn-coder/EmoPi?style=for-the-badge" alt="All Languages" />
  <img src="https://img.shields.io/badge/license-MIT-1a1a1a?style=for-the-badge" alt="License" />
</p>

# EmotiCreate

A full-stack web application for building and animating custom emojis with AI-assisted smoothing.

<p align="center">
  <a href="https://github.com/xn-coder/EmoPi/stargazers">
    <img src="https://img.shields.io/github/stars/xn-coder/EmoPi?style=social" alt="GitHub stars">
  </a>
  <a href="https://github.com/xn-coder/EmoPi/network/members">
    <img src="https://img.shields.io/github/forks/xn-coder/EmoPi?style=social" alt="GitHub forks">
  </a>
</p>

## 📖 Overview

**EmotiCreate** is a web-based emoji builder and animator. Users can construct custom emoji faces by selecting facial features, animate emojis via a timeline with multiple frames, and use AI to smooth abrupt transitions between animation frames. Emojis can be exported as GIFs/stickers for messaging apps.

The app features a "random playback" mode that cycles through emoji presets, and displays real-time clock/date overlays on the emoji.

## ✨ Features

- **Custom Emoji Builder**: Select facial features (eyes, mouth, eyebrows) to construct unique emoji faces.
- **Animation Timeline**: Animate emojis via a timeline with multiple frames.
- **AI-Assisted Smoothing**: Use Google Genkit AI to smooth abrupt transitions between animation frames.
- **Random Playback Mode**: Cycle through emoji presets automatically.
- **Real-time Clock/Date Overlays**: Display real-time time and date on the emoji.
- **Export as GIF/Sticker**: Export animated emojis for messaging apps.

## 🧰 Tech Stack & Dependencies

| Category | Details |
|---|---|
| **Framework** | Next.js 15.3.8 (App Router, `src/app/`), React 18.3.1 |
| **Styling** | Tailwind CSS 3.4.1 (custom `tailwind.config.ts` with Poppins font, color variables), `tailwind-merge`, `class-variance-authority` |
| **UI Components** | Radix UI primitives + `lucide-react` icons |
| **State & Forms** | React Hook Form `^7.54.2`, Zod validation, `@hookform/resolvers` |
| **Charts** | `recharts` |
| **Carousel** | `embla-carousel-react` |
| **Date/Time** | `date-fns` |
| **AI/ML** | Google Genkit `^1.0.0` with `googleAI` plugin, Gemini `googleai/gemini-2.5-flash` model |
| **Other** | `firebase` `^11.9.1`, `patch-package` |

## 📁 Repository Images

![Preview](public/emojis/anguished-face_1f627.webp) ![Preview](public/emojis/clapper-board_1f3ac.webp) ![Preview](public/emojis/clapping-hands_1f44f.webp) ![Preview](public/emojis/classical-building_1f3db-fe0f.webp) ![Preview](public/emojis/disappointed-face_1f61e.webp) ![Preview](public/emojis/disguised-face_1f978.webp) ![Preview](public/emojis/grinning-squinting-face_1f606.webp) ![Preview](public/emojis/mosquito_1f99f.webp) ![Preview](public/emojis/penguin_1f427.webp) ![Preview](public/emojis/squinting-face-with-tongue_1f61d.webp) ![Preview](.idx/icon.png) ![Preview](public/emojis/1st-place-medal_1f947.webp)

## 🏗️ Architecture & Flow Diagram

```mermaid
flowchart TD
    subgraph Frontend
        P[page.tsx: Global State] -->|renders| EB[EmojiBuilder]
        EB -->|displays| EP[EmojiPreview]
        EP -->|applies transition| CSS[Transition Animations]
    end
    subgraph Backend
        P -->|Server Actions| AI[Genkit AI Flows]
        AI -->|smooths| EP
    end
    style Frontend fill:#e3f2fd,stroke:#1e3a8a,stroke-width:2px
    style Backend fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px
```

## ⚙️ Installation & Commands

| Command | Description |
|---|---|
| `pnpm dev` | Starts development server with `next dev --turbopack -p 9002` |
| `pnpm build` | Production build: `NODE_ENV=production next build` |
| `pnpm start` | Start production server: `next start` |
| `pnpm lint` | Run Next.js linter: `next lint` |
| `pnpm typecheck` | Type check: `tsc --noEmit` |

### Environment Variables

The project references `.env` files via `config()` in `src/ai/dev.ts` (dotenv). No `.env` file is present in the tree; `next.config.ts` has `ignoreBuildErrors: true`. `apphosting.yaml` configures Firebase App Hosting (`maxInstances: 1`). `next.config.ts` allows remote images from `placehold.co`, `unsplash.com`, `picsum.photos`.

## 📂 Project Structure

```mermaid
graph TD
    src --> app
    src --> components
    src --> lib
    src --> ai
    src --> hooks
    src --> public/emojis

    app --> app/actions.ts
    app --> app/globals.css
    app --> app/layout.tsx
    app --> app/page.tsx

    components --> emoji-builder.tsx
    components --> emoji-preview.tsx
    components --> icons
    components --> ui

    lib --> emojis.json
    lib --> schemas.ts
    lib --> types.ts
    lib --> utils.ts

    ai --> dev.ts
    ai --> genkit.ts
    ai --> flows/emoji-reaction-flow.ts
    ai --> flows/smooth-animation-transitions.ts
```

## 🤝 Contributing

Contributions are always welcome! If you have suggestions, bug reports, or want to contribute code, please open an issue or pull request. Let's make EmotiCreate even better together!

## 📜 License

This project is licensed under the MIT License. See the `LICENSE` file for more details.

---

<p align="center">🤖 Auto-generated with AI README Engine</p>

<!-- readme-builder:fingerprint=0a0b0b168205bdf1 -->
