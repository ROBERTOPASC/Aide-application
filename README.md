# Midjourney Prompt Generator

A comprehensive React single-page application for creating and managing Midjourney prompts with advanced features.

## Features

### Core Features
- 📤 Upload TXT/DOCX/PDF files with structured vocabulary
- 🔍 Real-time search functionality
- ⭐ Favorites system
- 🌙 Dark mode support
- ⋮⋮ Drag-and-drop priority reordering
- 👁️ Real-time prompt preview
- 📊 Usage statistics
- 📜 History of last 10 prompts
- 📱 Fully responsive design

### New Features (v2.0)

#### 📚 Template Library
- 5 pre-configured templates by style:
  - 🎨 Portrait artistique (5 terms)
  - 🏞️ Paysage naturel (7 terms)
  - ⚡ Scène d'action dynamique (6 terms)
  - 🌙 Ambiance nocturne (8 terms)
  - 🎭 Style vintage/rétro (6 terms)
- One-click template loading
- Automatic term selection and weight assignment

#### 💾 Project Save/Load System
- Save complete configurations with custom names
- Store selections, weights, and metadata
- Load saved projects instantly
- Delete unwanted projects
- View project details (name, selections count, date)
- Persistent storage in localStorage

#### 🎲 Automatic Variations Generator
- Generate 5 variations of any prompt
- Intelligent term swapping with synonyms
- Keep core structure while adding variety
- Copy individual variations
- Regenerate variations on demand

#### 📁 Collections/Folders
- Create custom collections of favorite terms
- Add terms from any category to collections
- Apply entire collections to current selection
- Manage collections (create, rename, delete)
- View terms in each collection
- Remove specific terms from collections

## Installation

```bash
npm install
```

## Development

```bash
npm run dev
```

## Build

```bash
npm run build
```

## Usage

1. **Load a vocabulary file** (TXT, DOCX, or PDF)
2. **Click "Lancer l'aide"** to activate the assistant
3. **Browse or search** for terms
4. **Select terms** by checking boxes
5. **Set priorities** using drag-and-drop or number inputs
6. **Preview** the prompt in real-time
7. **Generate** the final prompt
8. **Use advanced features**:
   - Load a template for quick start
   - Save your configuration as a project
   - Generate variations of the prompt
   - Add terms to collections for reuse

## Technologies

- React 18
- Vite
- Tailwind CSS (utility classes via inline styles)
- Lucide React (icons)
- localStorage (persistence)

## License

MIT
