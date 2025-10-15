# Keeper Notes React App

A Google Keep-inspired note-taking app built with React and Vite. Features a collapsible sidebar, Material UI icons, and a modern UI.

## Features
- Add, view, and delete notes
- Responsive sidebar with toggle button (like Google Keep)
- Material UI v5 icons and components
- Modern, clean design

## Getting Started

### Prerequisites
- Node.js (v16 or newer recommended)
- npm

### Installation
```bash
npm install
```

### Running the App (Development)
```bash
npm run dev
```

Open the local URL shown in your terminal (usually http://localhost:5173).

### Building for Production
```bash
npm run build
```

### Preview Production Build
```bash
npm run preview
```

## Project Structure
- `src/components/` — React components (Sidebar, Note, etc.)
- `src/components/Sidebar.css` — Sidebar and header styles
- `public/` — Static assets

## Troubleshooting
- **Sidebar styles not loading?** Ensure `Sidebar.css` is in `src/components` and imported as `import "./Sidebar.css";`.
- **Vite import errors?** Do not import CSS from `public/` in JS/JSX files.
- **Icons not showing?** Make sure `@mui/icons-material` is installed and imports use `@mui/icons-material`.

## License
MIT
