# New Features Documentation

## 1. Template Library by Style 📚

### Location
- Click the **BookOpen** icon in the top-right header
- Opens "Bibliothèque de Templates" modal

### Features
- 5 pre-configured templates:
  1. **🎨 Portrait artistique** - 5 terms for portrait photography
  2. **🏞️ Paysage naturel** - 7 terms for natural landscapes
  3. **⚡ Scène d'action dynamique** - 6 terms for action scenes
  4. **🌙 Ambiance nocturne** - 8 terms for night scenes
  5. **🎭 Style vintage/rétro** - 6 terms for vintage aesthetics

### Usage
1. Open the templates modal
2. Click on any template card to load it
3. The template automatically:
   - Selects matching terms from your loaded vocabulary
   - Assigns weights in order of importance
   - Clears previous selections

### Implementation
- Templates are defined in the `TEMPLATES` constant
- The `chargerTemplate()` function searches the structure data for matching terms
- Smart matching: searches for terms that include template keywords or vice versa

---

## 2. Project Save/Load System 💾

### Location
- Click the **FolderOpen** icon in the top-right header
- Opens "Mes Projets" modal

### Features
- **Save current configuration**: Name your project and save selections + weights
- **Project metadata**: Name, number of selections, date/time
- **Load projects**: Restore any saved configuration with one click
- **Delete projects**: Remove unwanted saved projects
- **Persistence**: All projects stored in localStorage

### Usage
1. Configure your prompt with selections and weights
2. Open the projects modal
3. Enter a project name in the input field
4. Click "Sauvegarder"
5. To load: Click "Charger" on any saved project
6. To delete: Click the trash icon

### Implementation
- Projects stored in `savedProjects` state
- Persisted to localStorage via useEffect
- Each project includes: id, name, selections, poids, timestamp, nbSelections
- Functions: `sauvegarderProjet()`, `chargerProjet()`, `supprimerProjet()`

---

## 3. Automatic Variations Generator 🎲

### Location
- Button appears after generating a prompt
- "Générer 5 variantes" button below the generated prompt
- Opens "Variations du Prompt" modal

### Features
- Generates 5 different variations of your prompt
- **Intelligent swapping**: Uses synonym dictionary for replacements
- Preserves core structure while adding variety
- Copy any variation individually
- Regenerate variations on demand

### Synonym Dictionary
Includes mappings like:
- golden hour → blue hour, magic hour, twilight
- soft lighting → dramatic lighting, natural lighting, studio lighting
- bokeh → shallow depth of field, defocused background
- portrait → headshot, close-up portrait
- landscape → vista, panorama, scenic view
- vintage → retro, classic, old-style
- And more...

### Usage
1. Generate your prompt first
2. Click "Générer 5 variantes"
3. Review the variations in the modal
4. Click "Copier" on any variation to copy it
5. Click "Régénérer les variations" for new options

### Implementation
- Function: `genererVariations()`
- Algorithm randomly replaces 1-2 terms per variation
- Searches synonym dictionary for intelligent replacements
- Falls back to shuffling if no synonym found
- Displays in modal with copy buttons

---

## 4. Collections/Folders for Organization 📁

### Location
- Click the **Folder** icon in the top-right header
- Opens "Mes Collections" modal
- **Add to collection** button (FolderPlus icon) appears next to each term

### Features
- **Create collections**: Organize your favorite term combinations
- **Add terms**: Hover over FolderPlus icon on any term to add to collections
- **View contents**: See all terms in each collection
- **Apply collections**: Load all terms from a collection at once
- **Remove terms**: Click X on any term in a collection
- **Delete collections**: Remove entire collections

### Usage

#### Creating a Collection
1. Open the collections modal
2. Enter a name in the input field
3. Click "Créer"

#### Adding Terms to a Collection
1. Find a term you like in the main interface
2. Hover over the FolderPlus icon next to the term
3. A dropdown appears showing your collections
4. Click on a collection name to add the term

#### Applying a Collection
1. Open the collections modal
2. Find the collection you want
3. Click "Appliquer"
4. All terms in the collection are added to your current selections

#### Managing Collections
- View term count and names in each collection
- Remove individual terms with the X button
- Delete entire collections with the trash icon

### Implementation
- Collections stored in `collections` state
- Persisted to localStorage via useEffect
- Each collection includes: id, name, termeKeys, termeNames, timestamp
- Functions: 
  - `creerCollection()`
  - `ajouterTermeACollection()`
  - `retirerTermeDeCollection()`
  - `appliquerCollection()`
  - `supprimerCollection()`

---

## Technical Implementation Notes

### State Management
All new features use React hooks:
- `useState` for UI state and data
- `useEffect` for localStorage persistence
- Proper cleanup and synchronization

### LocalStorage Keys
- `midjourney_projects`: Saved projects
- `midjourney_collections`: Term collections
- Existing: `midjourney_favoris`, `midjourney_historique`, `midjourney_darkmode`

### Dark Mode Support
All modals and UI elements support dark mode:
- Conditional classes based on `darkMode` state
- Consistent color schemes across all features
- Proper contrast for readability

### Mobile Responsiveness
- All modals use responsive max-width
- Grid layouts adapt to screen size
- Touch-friendly buttons and interactions
- Proper overflow handling

### Icons
New Lucide React icons used:
- `BookOpen`: Templates
- `FolderOpen`: Projects
- `Folder`: Collections
- `FolderPlus`: Add to collection
- `Shuffle`: Variations
- `Download`: Load/Apply actions
- `Plus`: Create new

---

## User Flow Examples

### Quick Start with Template
1. Load vocabulary file
2. Click "Lancer l'aide"
3. Click BookOpen icon
4. Select "Portrait artistique"
5. Review auto-selected terms
6. Click "Générer le Prompt"

### Build and Save a Project
1. Load vocabulary and activate aide
2. Select and prioritize terms manually
3. Click FolderOpen icon
4. Name your project "Mon Portrait Dramatique"
5. Click "Sauvegarder"
6. Later: reload the project anytime

### Create Reusable Collection
1. Browse terms and find favorites
2. Create new collection "Mes Lumières"
3. Hover over light-related terms
4. Add each to "Mes Lumières" collection
5. Later: apply entire collection in one click

### Generate Variations
1. Create and generate your base prompt
2. Click "Générer 5 variantes"
3. Review different versions
4. Copy the best variation
5. Or regenerate for more options
