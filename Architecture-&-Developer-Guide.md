# 🛠️ Architecture & Developer Guide

## Tech Stack
* **Framework**: [Electron](https://www.electronjs.org/)
* **Bundler**: [electron-vite](https://electron-vite.org/)
* **Frontend**: React 18, TypeScript, Tailwind CSS
* **Icons**: [Lucide React](https://lucide.dev/)
* **Packaging**: electron-builder

---

## Project Structure

```text
tweakr/
├── src/
│   ├── main/                 # Electron main process
│   │   ├── index.ts          # Window creation, lifecycle, and IPC handlers
│   │   └── tweaks.ts         # Native Windows registry and powercfg executions
│   ├── preload/              # Secure IPC bridge
│   │   └── index.ts          # Exposes tweakrAPI to the renderer world
│   └── renderer/             # React application
│       ├── src/
│       │   ├── components/   # Sidebar, TitleBar, StatusBar
│       │   ├── pages/        # Dashboard, Display, Power, Advanced, Tweaks
│       │   ├── App.tsx       # Router configuration
│       │   └── main.tsx      # Entry root
├── versions/                 # Built executable outputs
└── package.json