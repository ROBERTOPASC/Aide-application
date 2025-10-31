# Changelog

## [2.0.0] - 2024-10-31

### Added - 4 Major Features

#### 📚 Template Library by Style
- Added 5 pre-configured templates with pre-selected terms and weights:
  - 🎨 Portrait artistique (5 terms)
  - 🏞️ Paysage naturel (7 terms)
  - ⚡ Scène d'action dynamique (6 terms)
  - 🌙 Ambiance nocturne (8 terms)
  - 🎭 Style vintage/rétro (6 terms)
- Template modal with grid layout
- One-click template loading with automatic term matching
- Smart term search algorithm that finds relevant terms from vocabulary
- BookOpen icon button in header for quick access

#### 💾 Project Save/Load System
- Complete configuration save/load functionality
- Project metadata: name, selections count, timestamp
- Save current selections and weights with custom project name
- Load saved projects to restore exact configuration
- Delete unwanted projects
- Project list with formatted date/time display
- Persistent storage in localStorage (key: `midjourney_projects`)
- FolderOpen icon button in header with badge counter

#### 🎲 Automatic Variations Generator
- Generate 5 variations of any prompt automatically
- Intelligent synonym-based term swapping:
  - 12+ synonym mappings (golden hour, soft lighting, bokeh, etc.)
  - Preserves prompt structure while adding variety
  - Falls back to shuffling when no synonyms available
- Individual copy buttons for each variation
- Regenerate variations on demand
- Variations modal with clean list view
- "Générer 5 variantes" button next to generated prompt
- Shuffle icon for variations

#### 📁 Collections/Folders for Organization
- Create custom named collections of favorite terms
- Add terms to collections via dropdown menu:
  - FolderPlus icon on each term
  - Hover to reveal collection dropdown
  - One-click add to any collection
- View all terms in each collection with badges
- Apply entire collection to current selections
- Remove individual terms from collections
- Delete collections
- Collection metadata: name, term count
- Persistent storage in localStorage (key: `midjourney_collections`)
- Folder icon button in header with badge counter

### Changed
- Updated header with 3 new icon buttons (Templates, Projects, Collections)
- Enhanced term UI with FolderPlus icon for collection management
- Updated prompt actions bar with "Générer 5 variantes" button
- Modified Share button color to indigo (was purple, now purple is for variations)
- Updated instructions section with 4 new feature descriptions

### Technical Improvements
- Added 13 new state variables for feature management
- Added 4 new localStorage persistence effects
- Implemented 15+ new handler functions
- Added 4 comprehensive modal components
- Enhanced term component with collection dropdown
- All features support dark mode
- All features are mobile responsive
- Proper error handling and user feedback
- Smart synonym dictionary for variations (12+ mappings)

### New Icons (lucide-react)
- `BookOpen` - Templates
- `FolderOpen` - Projects
- `Folder` - Collections
- `FolderPlus` - Add to collection
- `Shuffle` - Variations
- `Download` - Load/Apply actions
- `Plus` - Create new items

### Files Added
- `.gitignore` - Standard React/Node ignore patterns
- `package.json` - Project dependencies and scripts
- `vite.config.js` - Vite configuration
- `tailwind.config.js` - Tailwind CSS configuration
- `postcss.config.js` - PostCSS with Tailwind
- `.eslintrc.cjs` - ESLint configuration
- `index.html` - HTML entry point
- `src/App.jsx` - Main App component
- `src/main.jsx` - React entry point
- `src/index.css` - Global styles with Tailwind directives
- `src/MidjourneyPromptGenerator.jsx` - Main component (from "Code applciation")
- `README.md` - Comprehensive documentation
- `FEATURES.md` - Detailed feature documentation
- `CHANGELOG.md` - This changelog

### LocalStorage Keys
- `midjourney_projects` - Saved projects
- `midjourney_collections` - Term collections
- (Existing) `midjourney_favoris` - Favorite terms
- (Existing) `midjourney_historique` - Prompt history
- (Existing) `midjourney_darkmode` - Dark mode preference

## [1.0.0] - Previous Version

### Features
- Upload TXT/DOCX/PDF vocabulary files
- Hierarchical term structure (rubriques, sous-parties, termes)
- Real-time search across all terms
- Term selection with checkboxes
- Priority/weight system with drag-and-drop
- Favorites system
- Dark mode support
- Prompt generation and preview
- History of last 10 prompts
- Usage statistics
- Export to JSON
- Share functionality
- List/Grid view modes
- Collapsible sections
- Mobile responsive design
