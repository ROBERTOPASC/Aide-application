import React, { useState, useRef, useEffect, useMemo } from 'react';
import { Upload, Play, X, Sparkles, ChevronDown, ChevronUp, Search, Star, Sun, Moon, History, Save, Share2, Trash2, Copy, Check, Settings, TrendingUp, Grid, List, BookOpen, FolderOpen, Shuffle, FolderPlus, Folder, Plus, Download } from 'lucide-react';

// ============================================================================
// UTILITAIRES
// ============================================================================

const romanToArabic = (roman) => {
  const romanMap = {
    'I': 1, 'V': 5, 'X': 10, 'L': 50, 'C': 100, 'D': 500, 'M': 1000,
    'IV': 4, 'IX': 9, 'XL': 40, 'XC': 90, 'CD': 400, 'CM': 900
  };
  
  let result = 0;
  let i = 0;
  
  while (i < roman.length) {
    if (i + 1 < roman.length && romanMap[roman.substring(i, i + 2)]) {
      result += romanMap[roman.substring(i, i + 2)];
      i += 2;
    } else {
      result += romanMap[roman[i]] || 0;
      i += 1;
    }
  }
  
  return result;
};

const parseFileContent = (content) => {
  const structure = {};
  const lines = content.split('\n');
  
  let currentRubrique = null;
  let currentSousPartie = null;
  
  const rubriquePattern = /^([IVXLCDM]+)\.\s+(.+)$/;
  const sousPartiePattern = /^(\d+)\.\s+(.+)$/;
  const elementPattern = /^([a-z])\.\s+(.+?)\s*\/Description:\s*(.*)$/;
  const elementSimplePattern = /^([a-z])\.\s+(.+)$/;
  
  lines.forEach((line) => {
    const trimmedLine = line.trim();
    if (!trimmedLine) return;
    
    if (trimmedLine.toLowerCase().includes('introduction') || 
        trimmedLine.toLowerCase().includes('guide de vocabulaire')) {
      return;
    }
    
    const rubriqueMatch = trimmedLine.match(rubriquePattern);
    if (rubriqueMatch) {
      const romanId = rubriqueMatch[1];
      const arabicId = romanToArabic(romanId).toString();
      const nom = rubriqueMatch[2].trim();
      
      structure[arabicId] = {
        nom: nom,
        romanId: romanId,
        sous_rubriques: {}
      };
      currentRubrique = arabicId;
      currentSousPartie = null;
      return;
    }
    
    const sousPartieMatch = trimmedLine.match(sousPartiePattern);
    if (sousPartieMatch && currentRubrique) {
      const sousId = sousPartieMatch[1];
      const sousNom = sousPartieMatch[2].trim();
      
      structure[currentRubrique].sous_rubriques[sousId] = {
        nom: sousNom,
        termes: []
      };
      currentSousPartie = sousId;
      return;
    }
    
    const elementMatch = trimmedLine.match(elementPattern);
    if (elementMatch && currentRubrique && currentSousPartie) {
      const lettreId = elementMatch[1];
      const nom = elementMatch[2].trim();
      const description = elementMatch[3].trim();
      
      structure[currentRubrique].sous_rubriques[currentSousPartie].termes.push({
        id: lettreId,
        nom: nom,
        description: description
      });
      return;
    }
    
    const elementSimpleMatch = trimmedLine.match(elementSimplePattern);
    if (elementSimpleMatch && currentRubrique && currentSousPartie) {
      const lettreId = elementSimpleMatch[1];
      const nom = elementSimpleMatch[2].trim();
      
      const alreadyAdded = structure[currentRubrique].sous_rubriques[currentSousPartie].termes
        .some(t => t.id === lettreId);
      
      if (!alreadyAdded) {
        structure[currentRubrique].sous_rubriques[currentSousPartie].termes.push({
          id: lettreId,
          nom: nom,
          description: ''
        });
      }
    }
  });
  
  return structure;
};

// Icônes par catégorie
const getCategoryIcon = (rubriqueId, nom) => {
  const lowerNom = nom.toLowerCase();
  if (lowerNom.includes('couleur') || lowerNom.includes('palette')) return '🎨';
  if (lowerNom.includes('texture') || lowerNom.includes('motif')) return '🧵';
  if (lowerNom.includes('photo') || lowerNom.includes('appareil')) return '📷';
  if (lowerNom.includes('pose') || lowerNom.includes('humain')) return '👤';
  if (lowerNom.includes('scène') || lowerNom.includes('dynamique')) return '⚡';
  if (lowerNom.includes('matériau') || lowerNom.includes('finition')) return '💎';
  if (lowerNom.includes('fond') || lowerNom.includes('paysage')) return '🏞️';
  if (lowerNom.includes('médium') || lowerNom.includes('artistique')) return '🎭';
  if (lowerNom.includes('style')) return '🖼️';
  if (lowerNom.includes('lumière') || lowerNom.includes('éclairage')) return '💡';
  if (lowerNom.includes('caractéristique')) return '🧑';
  return '📁';
};

// Couleurs par catégorie
const getCategoryColor = (rubriqueId) => {
  const colors = ['blue', 'purple', 'green', 'orange', 'red', 'pink', 'indigo', 'teal', 'cyan', 'amber', 'rose', 'emerald'];
  return colors[parseInt(rubriqueId) % colors.length] || 'blue';
};

// ============================================================================
// TEMPLATES PRÉDÉFINIS
// ============================================================================

const TEMPLATES = [
  {
    id: 'portrait-artistique',
    name: '🎨 Portrait artistique',
    description: 'Portrait avec style artistique et éclairage professionnel',
    selections: {
      // Ces clés sont des exemples - elles seront adaptées dynamiquement
      portrait: 'Portrait',
      'soft-lighting': 'Soft lighting',
      'professional': 'Professional photography',
      'bokeh': 'Bokeh background',
      'golden-hour': 'Golden hour'
    },
    poids: {
      portrait: 1,
      'soft-lighting': 2,
      'professional': 3,
      'bokeh': 4,
      'golden-hour': 5
    }
  },
  {
    id: 'paysage-naturel',
    name: '🏞️ Paysage naturel',
    description: 'Paysage naturel avec lumière naturelle',
    selections: {
      landscape: 'Landscape',
      nature: 'Nature',
      mountains: 'Mountains',
      'blue-hour': 'Blue hour',
      'wide-angle': 'Wide angle',
      'cinematic': 'Cinematic',
      '8k': '8K resolution'
    },
    poids: {
      landscape: 1,
      nature: 2,
      mountains: 3,
      'blue-hour': 4,
      'wide-angle': 5,
      'cinematic': 6,
      '8k': 7
    }
  },
  {
    id: 'action-dynamique',
    name: '⚡ Scène d\'action dynamique',
    description: 'Scène d\'action avec mouvement et énergie',
    selections: {
      action: 'Action scene',
      dynamic: 'Dynamic pose',
      motion: 'Motion blur',
      energy: 'High energy',
      dramatic: 'Dramatic lighting',
      'fast-shutter': 'Fast shutter speed'
    },
    poids: {
      action: 1,
      dynamic: 2,
      motion: 3,
      energy: 4,
      dramatic: 5,
      'fast-shutter': 6
    }
  },
  {
    id: 'ambiance-nocturne',
    name: '🌙 Ambiance nocturne',
    description: 'Scène de nuit avec éclairage ambiant',
    selections: {
      night: 'Night scene',
      moonlight: 'Moonlight',
      'city-lights': 'City lights',
      neon: 'Neon lighting',
      stars: 'Starry sky',
      'long-exposure': 'Long exposure',
      atmospheric: 'Atmospheric',
      moody: 'Moody'
    },
    poids: {
      night: 1,
      moonlight: 2,
      'city-lights': 3,
      neon: 4,
      stars: 5,
      'long-exposure': 6,
      atmospheric: 7,
      moody: 8
    }
  },
  {
    id: 'vintage-retro',
    name: '🎭 Style vintage/rétro',
    description: 'Style rétro avec esthétique vintage',
    selections: {
      vintage: 'Vintage style',
      retro: 'Retro aesthetic',
      'film-grain': 'Film grain',
      'sepia-tone': 'Sepia tone',
      'old-photo': 'Old photograph',
      nostalgic: 'Nostalgic'
    },
    poids: {
      vintage: 1,
      retro: 2,
      'film-grain': 3,
      'sepia-tone': 4,
      'old-photo': 5,
      nostalgic: 6
    }
  }
];

// ============================================================================
// COMPOSANT PRINCIPAL
// ============================================================================

export default function MidjourneyPromptGenerator() {
  const [structureData, setStructureData] = useState(null);
  const [aideActive, setAideActive] = useState(false);
  const [selections, setSelections] = useState({});
  const [poids, setPoids] = useState({});
  const [promptGenere, setPromptGenere] = useState('');
  const [fileName, setFileName] = useState('');
  const [error, setError] = useState('');
  const [loading, setLoading] = useState(false);
  const [expandedSections, setExpandedSections] = useState({});
  const [searchTerm, setSearchTerm] = useState('');
  const [darkMode, setDarkMode] = useState(false);
  const [favoris, setFavoris] = useState({});
  const [historique, setHistorique] = useState([]);
  const [showHistory, setShowHistory] = useState(false);
  const [showStats, setShowStats] = useState(false);
  const [copied, setCopied] = useState(false);
  const [draggedItem, setDraggedItem] = useState(null);
  const [viewMode, setViewMode] = useState('list'); // 'list' ou 'grid'
  
  // Nouveaux états pour les fonctionnalités
  const [showTemplates, setShowTemplates] = useState(false);
  const [showProjects, setShowProjects] = useState(false);
  const [savedProjects, setSavedProjects] = useState([]);
  const [projectName, setProjectName] = useState('');
  const [showCollections, setShowCollections] = useState(false);
  const [collections, setCollections] = useState([]);
  const [newCollectionName, setNewCollectionName] = useState('');
  const [showVariations, setShowVariations] = useState(false);
  const [variations, setVariations] = useState([]);
  const [copiedVariation, setCopiedVariation] = useState(null);
  
  const fileInputRef = useRef(null);
  
  // Charger les données sauvegardées
  useEffect(() => {
    const savedFavoris = localStorage.getItem('midjourney_favoris');
    const savedHistorique = localStorage.getItem('midjourney_historique');
    const savedDarkMode = localStorage.getItem('midjourney_darkmode');
    const savedProjects = localStorage.getItem('midjourney_projects');
    const savedCollections = localStorage.getItem('midjourney_collections');
    
    if (savedFavoris) setFavoris(JSON.parse(savedFavoris));
    if (savedHistorique) setHistorique(JSON.parse(savedHistorique));
    if (savedDarkMode) setDarkMode(JSON.parse(savedDarkMode));
    if (savedProjects) setSavedProjects(JSON.parse(savedProjects));
    if (savedCollections) setCollections(JSON.parse(savedCollections));
  }, []);
  
  // Sauvegarder les favoris
  useEffect(() => {
    localStorage.setItem('midjourney_favoris', JSON.stringify(favoris));
  }, [favoris]);
  
  // Sauvegarder l'historique
  useEffect(() => {
    localStorage.setItem('midjourney_historique', JSON.stringify(historique));
  }, [historique]);
  
  // Sauvegarder le mode sombre
  useEffect(() => {
    localStorage.setItem('midjourney_darkmode', JSON.stringify(darkMode));
  }, [darkMode]);
  
  // Sauvegarder les projets
  useEffect(() => {
    localStorage.setItem('midjourney_projects', JSON.stringify(savedProjects));
  }, [savedProjects]);
  
  // Sauvegarder les collections
  useEffect(() => {
    localStorage.setItem('midjourney_collections', JSON.stringify(collections));
  }, [collections]);
  
  // Lecture de fichiers
  const readTextFile = (file) => {
    return new Promise((resolve, reject) => {
      const reader = new FileReader();
      reader.onload = (e) => resolve(e.target.result);
      reader.onerror = () => reject(new Error('Erreur de lecture du fichier TXT'));
      reader.readAsText(file, 'UTF-8');
    });
  };
  
  const handleFileUpload = async (event) => {
    const file = event.target.files[0];
    if (!file) return;
    
    setFileName(file.name);
    setError('');
    setLoading(true);
    
    try {
      const content = await readTextFile(file);
      const parsed = parseFileContent(content);
      
      if (Object.keys(parsed).length === 0) {
        setError('⚠️ Aucune rubrique détectée. Vérifiez le format du fichier.');
        setLoading(false);
        return;
      }
      
      setStructureData(parsed);
      setLoading(false);
      
    } catch (err) {
      setError('❌ ' + err.message);
      setLoading(false);
    }
  };
  
  const handleLancerAide = () => {
    if (!structureData) {
      setError('⚠️ Veuillez d\'abord charger un fichier');
      return;
    }
    
    setAideActive(true);
    setSelections({});
    setPoids({});
    setPromptGenere('');
    setError('');
    
    const expanded = {};
    Object.keys(structureData).forEach(rubId => {
      Object.keys(structureData[rubId].sous_rubriques).forEach(sousId => {
        expanded[`${rubId}_${sousId}`] = false;
      });
    });
    setExpandedSections(expanded);
  };
  
  const handleFermerAide = () => {
    setAideActive(false);
    setSelections({});
    setPoids({});
    setPromptGenere('');
    setError('');
    setExpandedSections({});
    setSearchTerm('');
  };
  
  const toggleSection = (key) => {
    setExpandedSections(prev => ({
      ...prev,
      [key]: !prev[key]
    }));
  };
  
  const toggleAllSections = (expand) => {
    const newExpanded = {};
    Object.keys(structureData || {}).forEach(rubId => {
      Object.keys(structureData[rubId].sous_rubriques).forEach(sousId => {
        newExpanded[`${rubId}_${sousId}`] = expand;
      });
    });
    setExpandedSections(newExpanded);
  };
  
  const handleSelectionChange = (key, terme, isSelected) => {
    const newSelections = { ...selections };
    const newPoids = { ...poids };
    
    if (!isSelected) {
      delete newSelections[key];
      delete newPoids[key];
    } else {
      newSelections[key] = terme;
      if (!poids[key]) {
        const nbSelections = Object.keys(newSelections).length;
        newPoids[key] = nbSelections;
      }
    }
    
    setSelections(newSelections);
    setPoids(newPoids);
    setPromptGenere('');
  };
  
  const handlePoidsChange = (key, newValue) => {
    const newPoids = { ...poids };
    const oldValue = newPoids[key];
    const targetValue = parseInt(newValue);
    
    // Trouver la clé qui a actuellement le poids cible
    const conflictKey = Object.keys(newPoids).find(k => 
      k !== key && newPoids[k] === targetValue
    );
    
    if (conflictKey) {
      // Échanger les poids
      newPoids[conflictKey] = oldValue;
    }
    
    newPoids[key] = targetValue;
    setPoids(newPoids);
    setPromptGenere('');
  };
  
  const toggleFavori = (key) => {
    setFavoris(prev => ({
      ...prev,
      [key]: !prev[key]
    }));
  };
  
  const verifierPoidsUniques = () => {
    const poidsValues = Object.values(poids);
    const uniquePoids = new Set(poidsValues);
    return poidsValues.length === uniquePoids.size;
  };
  
  const genererPrompt = () => {
    if (!verifierPoidsUniques()) {
      setError('⚠️ Chaque poids doit être unique !');
      return;
    }
    
    const elements = Object.entries(selections).map(([key, value]) => ({
      poids: poids[key] || 999,
      texte: value
    }));
    
    elements.sort((a, b) => a.poids - b.poids);
    const prompt = elements.map(el => el.texte).join(', ');
    
    setPromptGenere(prompt);
    setError('');
    
    // Ajouter à l'historique
    if (prompt && !historique.includes(prompt)) {
      const newHistorique = [prompt, ...historique].slice(0, 10);
      setHistorique(newHistorique);
    }
  };
  
  const copierPrompt = () => {
    navigator.clipboard.writeText(promptGenere);
    setCopied(true);
    setTimeout(() => setCopied(false), 2000);
  };
  
  const chargerDepuisHistorique = (prompt) => {
    setPromptGenere(prompt);
    setShowHistory(false);
  };
  
  const supprimerHistorique = (index) => {
    const newHistorique = historique.filter((_, i) => i !== index);
    setHistorique(newHistorique);
  };
  
  const exporterPrompt = () => {
    const data = {
      prompt: promptGenere,
      selections: selections,
      poids: poids,
      date: new Date().toISOString()
    };
    
    const blob = new Blob([JSON.stringify(data, null, 2)], { type: 'application/json' });
    const url = URL.createObjectURL(blob);
    const a = document.createElement('a');
    a.href = url;
    a.download = `midjourney-prompt-${Date.now()}.json`;
    a.click();
  };
  
  // ============================================================================
  // FONCTIONS TEMPLATES
  // ============================================================================
  
  const chargerTemplate = (template) => {
    if (!structureData) {
      setError('⚠️ Veuillez d\'abord charger un fichier');
      return;
    }
    
    // Trouver les termes correspondants dans structureData
    const newSelections = {};
    const newPoids = {};
    let keyIndex = 0;
    
    Object.values(template.selections).forEach((termName, index) => {
      // Chercher le terme dans la structure
      Object.entries(structureData).forEach(([rubId, rubData]) => {
        Object.entries(rubData.sous_rubriques).forEach(([sousId, sousData]) => {
          sousData.termes.forEach((terme, termeIdx) => {
            if (terme.nom.toLowerCase().includes(termName.toLowerCase()) || 
                termName.toLowerCase().includes(terme.nom.toLowerCase())) {
              const key = `${rubId}_${sousId}_${termeIdx}`;
              if (!newSelections[key]) {
                newSelections[key] = terme.nom;
                newPoids[key] = index + 1;
                keyIndex++;
              }
            }
          });
        });
      });
    });
    
    setSelections(newSelections);
    setPoids(newPoids);
    setPromptGenere('');
    setShowTemplates(false);
    setError('');
  };
  
  // ============================================================================
  // FONCTIONS PROJETS
  // ============================================================================
  
  const sauvegarderProjet = () => {
    if (!projectName.trim()) {
      setError('⚠️ Veuillez entrer un nom de projet');
      return;
    }
    
    if (Object.keys(selections).length === 0) {
      setError('⚠️ Aucune sélection à sauvegarder');
      return;
    }
    
    const newProject = {
      id: Date.now().toString(),
      name: projectName.trim(),
      selections: selections,
      poids: poids,
      timestamp: new Date().toISOString(),
      nbSelections: Object.keys(selections).length
    };
    
    setSavedProjects([newProject, ...savedProjects]);
    setProjectName('');
    setError('');
    alert(`✅ Projet "${newProject.name}" sauvegardé !`);
  };
  
  const chargerProjet = (project) => {
    setSelections(project.selections);
    setPoids(project.poids);
    setPromptGenere('');
    setShowProjects(false);
    setError('');
  };
  
  const supprimerProjet = (projectId) => {
    if (confirm('Êtes-vous sûr de vouloir supprimer ce projet ?')) {
      setSavedProjects(savedProjects.filter(p => p.id !== projectId));
    }
  };
  
  // ============================================================================
  // FONCTIONS COLLECTIONS
  // ============================================================================
  
  const creerCollection = () => {
    if (!newCollectionName.trim()) {
      setError('⚠️ Veuillez entrer un nom de collection');
      return;
    }
    
    const newCollection = {
      id: Date.now().toString(),
      name: newCollectionName.trim(),
      termeKeys: [],
      timestamp: new Date().toISOString()
    };
    
    setCollections([newCollection, ...collections]);
    setNewCollectionName('');
    setError('');
  };
  
  const ajouterTermeACollection = (collectionId, termeKey, termeName) => {
    setCollections(collections.map(col => {
      if (col.id === collectionId) {
        if (!col.termeKeys.includes(termeKey)) {
          return {
            ...col,
            termeKeys: [...col.termeKeys, termeKey],
            termeNames: [...(col.termeNames || []), termeName]
          };
        }
      }
      return col;
    }));
  };
  
  const retirerTermeDeCollection = (collectionId, termeKey) => {
    setCollections(collections.map(col => {
      if (col.id === collectionId) {
        const index = col.termeKeys.indexOf(termeKey);
        return {
          ...col,
          termeKeys: col.termeKeys.filter(k => k !== termeKey),
          termeNames: (col.termeNames || []).filter((_, i) => i !== index)
        };
      }
      return col;
    }));
  };
  
  const appliquerCollection = (collection) => {
    const newSelections = { ...selections };
    const newPoids = { ...poids };
    let currentMaxPoids = Math.max(...Object.values(poids), 0);
    
    collection.termeKeys.forEach((key, index) => {
      if (!newSelections[key] && collection.termeNames && collection.termeNames[index]) {
        newSelections[key] = collection.termeNames[index];
        newPoids[key] = currentMaxPoids + index + 1;
      }
    });
    
    setSelections(newSelections);
    setPoids(newPoids);
    setPromptGenere('');
    setShowCollections(false);
  };
  
  const supprimerCollection = (collectionId) => {
    if (confirm('Êtes-vous sûr de vouloir supprimer cette collection ?')) {
      setCollections(collections.filter(c => c.id !== collectionId));
    }
  };
  
  // ============================================================================
  // FONCTIONS VARIATIONS
  // ============================================================================
  
  const genererVariations = () => {
    if (!promptGenere) {
      setError('⚠️ Veuillez d\'abord générer un prompt');
      return;
    }
    
    const termes = promptGenere.split(',').map(t => t.trim());
    const newVariations = [];
    
    // Dictionnaire de synonymes/variations
    const synonymes = {
      'golden hour': ['blue hour', 'magic hour', 'twilight'],
      'soft lighting': ['dramatic lighting', 'natural lighting', 'studio lighting'],
      'bokeh': ['shallow depth of field', 'defocused background', 'blurred background'],
      'portrait': ['headshot', 'close-up portrait', 'environmental portrait'],
      'landscape': ['vista', 'panorama', 'scenic view'],
      'cinematic': ['movie-like', 'film style', 'cinematic composition'],
      '8k': ['4k', 'high resolution', 'ultra detailed'],
      'professional': ['high-end', 'expert', 'studio quality'],
      'vintage': ['retro', 'classic', 'old-style'],
      'moody': ['atmospheric', 'dramatic', 'dark mood'],
      'night': ['evening', 'after dark', 'nighttime'],
      'action': ['dynamic', 'motion', 'movement']
    };
    
    // Générer 5 variations
    for (let i = 0; i < 5; i++) {
      const variation = [...termes];
      
      // Remplacer 1-2 termes aléatoirement
      const nbRemplacements = Math.random() > 0.5 ? 2 : 1;
      
      for (let j = 0; j < nbRemplacements; j++) {
        const indexToReplace = Math.floor(Math.random() * variation.length);
        const termeOriginal = variation[indexToReplace].toLowerCase();
        
        // Chercher un synonyme
        let replaced = false;
        for (const [key, syns] of Object.entries(synonymes)) {
          if (termeOriginal.includes(key)) {
            const randomSyn = syns[Math.floor(Math.random() * syns.length)];
            variation[indexToReplace] = randomSyn;
            replaced = true;
            break;
          }
        }
        
        // Si pas de synonyme trouvé, réorganiser
        if (!replaced && variation.length > 2) {
          const randomIndex = Math.floor(Math.random() * variation.length);
          const temp = variation[indexToReplace];
          variation[indexToReplace] = variation[randomIndex];
          variation[randomIndex] = temp;
        }
      }
      
      newVariations.push(variation.join(', '));
    }
    
    setVariations(newVariations);
    setShowVariations(true);
    setError('');
  };
  
  const copierVariation = (variation, index) => {
    navigator.clipboard.writeText(variation);
    setCopiedVariation(index);
    setTimeout(() => setCopiedVariation(null), 2000);
  };
  
  // Drag and drop pour réorganiser les poids
  const handleDragStart = (key) => {
    setDraggedItem(key);
  };
  
  const handleDragOver = (e) => {
    e.preventDefault();
  };
  
  const handleDrop = (targetKey) => {
    if (!draggedItem || draggedItem === targetKey) return;
    
    const newPoids = { ...poids };
    const temp = newPoids[draggedItem];
    newPoids[draggedItem] = newPoids[targetKey];
    newPoids[targetKey] = temp;
    
    setPoids(newPoids);
    setDraggedItem(null);
    setPromptGenere('');
  };
  
  const nbSelections = Object.keys(selections).length;
  const poidsValides = verifierPoidsUniques();
  
  // Filtrage par recherche
  const filteredStructure = useMemo(() => {
    if (!searchTerm || !structureData) return structureData;
    
    const filtered = {};
    Object.entries(structureData).forEach(([rubId, rubData]) => {
      const filteredSousRub = {};
      
      Object.entries(rubData.sous_rubriques).forEach(([sousId, sousData]) => {
        const filteredTermes = sousData.termes.filter(terme =>
          terme.nom.toLowerCase().includes(searchTerm.toLowerCase()) ||
          terme.description.toLowerCase().includes(searchTerm.toLowerCase())
        );
        
        if (filteredTermes.length > 0) {
          filteredSousRub[sousId] = {
            ...sousData,
            termes: filteredTermes
          };
        }
      });
      
      if (Object.keys(filteredSousRub).length > 0) {
        filtered[rubId] = {
          ...rubData,
          sous_rubriques: filteredSousRub
        };
      }
    });
    
    return filtered;
  }, [structureData, searchTerm]);
  
  // Statistiques
  const stats = useMemo(() => {
    const termeCounts = {};
    historique.forEach(prompt => {
      prompt.split(',').forEach(terme => {
        const clean = terme.trim();
        termeCounts[clean] = (termeCounts[clean] || 0) + 1;
      });
    });
    
    return Object.entries(termeCounts)
      .sort((a, b) => b[1] - a[1])
      .slice(0, 5);
  }, [historique]);
  
  // Prévisualisation en temps réel
  const previewPrompt = useMemo(() => {
    if (nbSelections === 0) return '';
    
    const elements = Object.entries(selections).map(([key, value]) => ({
      poids: poids[key] || 999,
      texte: value
    }));
    
    elements.sort((a, b) => a.poids - b.poids);
    return elements.map(el => el.texte).join(', ');
  }, [selections, poids, nbSelections]);
  
  const bgClass = darkMode ? 'bg-gray-900' : 'bg-gradient-to-br from-slate-50 to-slate-100';
  const cardBg = darkMode ? 'bg-gray-800' : 'bg-white';
  const textClass = darkMode ? 'text-gray-100' : 'text-slate-800';
  const textSecondary = darkMode ? 'text-gray-400' : 'text-slate-600';
  const borderClass = darkMode ? 'border-gray-700' : 'border-slate-200';
  
  return (
    <div className={`min-h-screen ${bgClass} p-4 md:p-8 transition-colors duration-300`}>
      <div className="max-w-7xl mx-auto">
        
        {/* EN-TÊTE */}
        <div className="text-center mb-6">
          <div className="flex items-center justify-between mb-4">
            <div className="flex-1" />
            <h1 className={`text-3xl md:text-4xl font-bold ${textClass} flex items-center justify-center gap-3`}>
              <Sparkles className="text-blue-500" size={36} />
              Générateur de Prompts Midjourney
            </h1>
            <div className="flex-1 flex justify-end gap-2">
              <button
                onClick={() => setShowTemplates(!showTemplates)}
                className={`p-2 rounded-lg ${cardBg} hover:bg-opacity-80 transition-colors`}
                title="Templates"
              >
                <BookOpen size={20} className={textSecondary} />
              </button>
              <button
                onClick={() => setShowProjects(!showProjects)}
                className={`p-2 rounded-lg ${cardBg} hover:bg-opacity-80 transition-colors relative`}
                title="Projets"
              >
                <FolderOpen size={20} className={textSecondary} />
                {savedProjects.length > 0 && (
                  <span className="absolute -top-1 -right-1 bg-blue-500 text-white text-xs rounded-full w-5 h-5 flex items-center justify-center">
                    {savedProjects.length}
                  </span>
                )}
              </button>
              <button
                onClick={() => setShowCollections(!showCollections)}
                className={`p-2 rounded-lg ${cardBg} hover:bg-opacity-80 transition-colors relative`}
                title="Collections"
              >
                <Folder size={20} className={textSecondary} />
                {collections.length > 0 && (
                  <span className="absolute -top-1 -right-1 bg-green-500 text-white text-xs rounded-full w-5 h-5 flex items-center justify-center">
                    {collections.length}
                  </span>
                )}
              </button>
              <button
                onClick={() => setDarkMode(!darkMode)}
                className={`p-2 rounded-lg ${cardBg} hover:bg-opacity-80 transition-colors`}
                title={darkMode ? 'Mode clair' : 'Mode sombre'}
              >
                {darkMode ? <Sun size={20} className="text-yellow-400" /> : <Moon size={20} className="text-slate-600" />}
              </button>
              <button
                onClick={() => setShowHistory(!showHistory)}
                className={`p-2 rounded-lg ${cardBg} hover:bg-opacity-80 transition-colors relative`}
                title="Historique"
              >
                <History size={20} className={textSecondary} />
                {historique.length > 0 && (
                  <span className="absolute -top-1 -right-1 bg-red-500 text-white text-xs rounded-full w-5 h-5 flex items-center justify-center">
                    {historique.length}
                  </span>
                )}
              </button>
              <button
                onClick={() => setShowStats(!showStats)}
                className={`p-2 rounded-lg ${cardBg} hover:bg-opacity-80 transition-colors`}
                title="Statistiques"
              >
                <TrendingUp size={20} className={textSecondary} />
              </button>
            </div>
          </div>
          <p className={`${textSecondary} text-sm md:text-base`}>
            Sélectionnez les termes spécifiques et ordonnez-les par priorité
          </p>
        </div>
        
        {/* ZONE DE CHARGEMENT */}
        <div className={`${cardBg} rounded-lg shadow-md p-4 md:p-6 mb-6 ${darkMode ? 'border border-gray-700' : ''}`}>
          <div className="grid grid-cols-1 md:grid-cols-3 gap-4">
            <div>
              <input
                ref={fileInputRef}
                type="file"
                accept=".txt,.docx,.pdf"
                onChange={handleFileUpload}
                className="hidden"
              />
              <button
                onClick={() => fileInputRef.current?.click()}
                disabled={loading}
                className={`w-full ${darkMode ? 'bg-gray-700 hover:bg-gray-600' : 'bg-slate-100 hover:bg-slate-200'} ${darkMode ? 'text-gray-100' : 'text-slate-700'} disabled:opacity-50 font-semibold py-3 px-4 rounded-lg transition-colors flex items-center justify-center gap-2`}
              >
                <Upload size={20} />
                <span className="truncate">
                  {loading ? 'Chargement...' : (fileName || 'Charger le guide')}
                </span>
              </button>
            </div>
            
            <div>
              <button
                onClick={handleLancerAide}
                disabled={!structureData || loading}
                className="w-full bg-blue-500 hover:bg-blue-600 disabled:bg-slate-300 disabled:cursor-not-allowed text-white font-semibold py-3 px-4 rounded-lg transition-colors flex items-center justify-center gap-2"
              >
                <Play size={20} />
                Lancer l'aide
              </button>
            </div>
            
            <div>
              <button
                onClick={handleFermerAide}
                disabled={!aideActive}
                className="w-full bg-red-500 hover:bg-red-600 disabled:bg-slate-300 disabled:cursor-not-allowed text-white font-semibold py-3 px-4 rounded-lg transition-colors flex items-center justify-center gap-2"
              >
                <X size={20} />
                Fermer l'aide
              </button>
            </div>
          </div>
          
          {error && (
            <div className="mt-4 bg-red-50 border border-red-200 text-red-700 px-4 py-3 rounded-lg text-sm">
              {error}
            </div>
          )}
        </div>
        
        {/* BARRE DE RECHERCHE + CONTRÔLES */}
        {aideActive && (
          <div className={`${cardBg} rounded-lg shadow-md p-4 mb-6 ${darkMode ? 'border border-gray-700' : ''}`}>
            <div className="flex flex-col md:flex-row gap-4">
              <div className="flex-1 relative">
                <Search className={`absolute left-3 top-1/2 transform -translate-y-1/2 ${textSecondary}`} size={20} />
                <input
                  type="text"
                  placeholder="Rechercher un terme..."
                  value={searchTerm}
                  onChange={(e) => setSearchTerm(e.target.value)}
                  className={`w-full pl-10 pr-4 py-2 ${darkMode ? 'bg-gray-700 text-gray-100 border-gray-600' : 'bg-white border-slate-300'} border rounded-lg focus:ring-2 focus:ring-blue-500 focus:border-transparent`}
                />
                {searchTerm && (
                  <button
                    onClick={() => setSearchTerm('')}
                    className="absolute right-3 top-1/2 transform -translate-y-1/2 text-gray-400 hover:text-gray-600"
                  >
                    <X size={16} />
                  </button>
                )}
              </div>
              
              <div className="flex gap-2">
                <button
                  onClick={() => toggleAllSections(true)}
                  className={`px-4 py-2 ${darkMode ? 'bg-gray-700 hover:bg-gray-600' : 'bg-slate-100 hover:bg-slate-200'} ${textClass} rounded-lg transition-colors flex items-center gap-2`}
                >
                  <ChevronDown size={18} />
                  <span className="hidden md:inline">Tout ouvrir</span>
                </button>
                <button
                  onClick={() => toggleAllSections(false)}
                  className={`px-4 py-2 ${darkMode ? 'bg-gray-700 hover:bg-gray-600' : 'bg-slate-100 hover:bg-slate-200'} ${textClass} rounded-lg transition-colors flex items-center gap-2`}
                >
                  <ChevronUp size={18} />
                  <span className="hidden md:inline">Tout fermer</span>
                </button>
                <button
                  onClick={() => setViewMode(viewMode === 'list' ? 'grid' : 'list')}
                  className={`px-4 py-2 ${darkMode ? 'bg-gray-700 hover:bg-gray-600' : 'bg-slate-100 hover:bg-slate-200'} ${textClass} rounded-lg transition-colors`}
                  title={viewMode === 'list' ? 'Vue grille' : 'Vue liste'}
                >
                  {viewMode === 'list' ? <Grid size={18} /> : <List size={18} />}
                </button>
              </div>
            </div>
          </div>
        )}
        
        {/* SÉLECTIONS ACTIVES (STICKY) */}
        {nbSelections > 0 && aideActive && (
          <div className={`sticky top-4 z-20 ${cardBg} rounded-lg shadow-lg p-4 mb-6 ${darkMode ? 'border-2 border-blue-500' : 'border-2 border-blue-200'}`}>
            <div className="flex items-center justify-between mb-3">
              <h3 className={`font-bold ${textClass} flex items-center gap-2`}>
                <Sparkles size={18} className="text-blue-500" />
                Sélections actives ({nbSelections})
              </h3>
              <button
                onClick={() => {
                  setSelections({});
                  setPoids({});
                  setPromptGenere('');
                }}
                className="text-red-500 hover:text-red-700 transition-colors"
                title="Tout effacer"
              >
                <Trash2 size={18} />
              </button>
            </div>
            
            <div className="space-y-2 max-h-48 overflow-y-auto">
              {Object.entries(selections)
                .sort((a, b) => (poids[a[0]] || 999) - (poids[b[0]] || 999))
                .map(([key, value]) => (
                  <div
                    key={key}
                    draggable
                    onDragStart={() => handleDragStart(key)}
                    onDragOver={handleDragOver}
                    onDrop={() => handleDrop(key)}
                    className={`flex items-center gap-2 p-2 ${darkMode ? 'bg-gray-700' : 'bg-blue-50'} rounded-lg cursor-move hover:shadow-md transition-all`}
                  >
                    <span className="text-lg">⋮⋮</span>
                    <span className={`font-bold ${darkMode ? 'text-blue-400' : 'text-blue-600'} min-w-[2rem]`}>
                      {poids[key] || '?'}
                    </span>
                    <span className={`flex-1 ${darkMode ? 'text-gray-200' : 'text-slate-700'}`}>
                      {value}
                    </span>
                    {favoris[key] && <Star size={14} className="text-yellow-500 fill-current" />}
                    <button
                      onClick={() => handleSelectionChange(key, value, false)}
                      className="text-red-500 hover:text-red-700"
                    >
                      <X size={16} />
                    </button>
                  </div>
                ))}
            </div>
            
            {/* PRÉVISUALISATION TEMPS RÉEL */}
            <div className="mt-4 pt-4 border-t border-slate-200">
              <div className="flex items-center justify-between mb-2">
                <span className={`text-sm font-medium ${textSecondary}`}>Aperçu du prompt :</span>
                {!poidsValides && (
                  <span className="text-xs text-red-500">⚠️ Poids en double</span>
                )}
              </div>
              <div className={`${darkMode ? 'bg-gray-700' : 'bg-white'} p-3 rounded-lg border ${borderClass} text-sm ${textClass} font-mono break-words`}>
                {previewPrompt || 'Aucune sélection'}
              </div>
            </div>
          </div>
        )}
        
        {/* HISTORIQUE MODAL */}
        {showHistory && (
          <div className="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 p-4">
            <div className={`${cardBg} rounded-lg shadow-xl max-w-2xl w-full max-h-[80vh] overflow-hidden`}>
              <div className="p-6 border-b border-slate-200">
                <div className="flex items-center justify-between">
                  <h3 className={`text-xl font-bold ${textClass} flex items-center gap-2`}>
                    <History size={24} />
                    Historique des prompts
                  </h3>
                  <button
                    onClick={() => setShowHistory(false)}
                    className="text-gray-400 hover:text-gray-600"
                  >
                    <X size={24} />
                  </button>
                </div>
              </div>
              
              <div className="p-6 overflow-y-auto max-h-[60vh]">
                {historique.length === 0 ? (
                  <p className={textSecondary}>Aucun prompt dans l'historique</p>
                ) : (
                  <div className="space-y-3">
                    {historique.map((prompt, index) => (
                      <div
                        key={index}
                        className={`p-4 ${darkMode ? 'bg-gray-700' : 'bg-slate-50'} rounded-lg flex items-start gap-3`}
                      >
                        <span className={`font-bold ${textSecondary} min-w-[2rem]`}>
                          #{index + 1}
                        </span>
                        <p className={`flex-1 ${textClass} text-sm`}>{prompt}</p>
                        <div className="flex gap-2">
                          <button
                            onClick={() => chargerDepuisHistorique(prompt)}
                            className="text-blue-500 hover:text-blue-700"
                            title="Réutiliser"
                          >
                            <Copy size={18} />
                          </button>
                          <button
                            onClick={() => supprimerHistorique(index)}
                            className="text-red-500 hover:text-red-700"
                            title="Supprimer"
                          >
                            <Trash2 size={18} />
                          </button>
                        </div>
                      </div>
                    ))}
                  </div>
                )}
              </div>
            </div>
          </div>
        )}
        
        {/* STATISTIQUES MODAL */}
        {showStats && (
          <div className="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 p-4">
            <div className={`${cardBg} rounded-lg shadow-xl max-w-2xl w-full`}>
              <div className="p-6 border-b border-slate-200">
                <div className="flex items-center justify-between">
                  <h3 className={`text-xl font-bold ${textClass} flex items-center gap-2`}>
                    <TrendingUp size={24} />
                    Statistiques d'utilisation
                  </h3>
                  <button
                    onClick={() => setShowStats(false)}
                    className="text-gray-400 hover:text-gray-600"
                  >
                    <X size={24} />
                  </button>
                </div>
              </div>
              
              <div className="p-6">
                {stats.length === 0 ? (
                  <p className={textSecondary}>Aucune statistique disponible</p>
                ) : (
                  <div className="space-y-4">
                    <h4 className={`font-semibold ${textClass} mb-3`}>
                      Termes les plus utilisés :
                    </h4>
                    {stats.map(([terme, count], index) => (
                      <div key={terme} className="flex items-center gap-3">
                        <span className={`font-bold text-2xl ${darkMode ? 'text-blue-400' : 'text-blue-600'} min-w-[2rem]`}>
                          #{index + 1}
                        </span>
                        <div className="flex-1">
                          <div className="flex items-center justify-between mb-1">
                            <span className={textClass}>{terme}</span>
                            <span className={textSecondary}>{count} fois</span>
                          </div>
                          <div className={`h-2 ${darkMode ? 'bg-gray-700' : 'bg-slate-200'} rounded-full overflow-hidden`}>
                            <div
                              className="h-full bg-blue-500 rounded-full transition-all duration-500"
                              style={{ width: `${(count / stats[0][1]) * 100}%` }}
                            />
                          </div>
                        </div>
                      </div>
                    ))}
                  </div>
                )}
              </div>
            </div>
          </div>
        )}
        
        {/* TEMPLATES MODAL */}
        {showTemplates && (
          <div className="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 p-4">
            <div className={`${cardBg} rounded-lg shadow-xl max-w-4xl w-full max-h-[80vh] overflow-hidden`}>
              <div className={`p-6 border-b ${borderClass}`}>
                <div className="flex items-center justify-between">
                  <h3 className={`text-xl font-bold ${textClass} flex items-center gap-2`}>
                    <BookOpen size={24} />
                    📚 Bibliothèque de Templates
                  </h3>
                  <button
                    onClick={() => setShowTemplates(false)}
                    className="text-gray-400 hover:text-gray-600"
                  >
                    <X size={24} />
                  </button>
                </div>
              </div>
              
              <div className="p-6 overflow-y-auto max-h-[60vh]">
                <div className="grid grid-cols-1 md:grid-cols-2 gap-4">
                  {TEMPLATES.map((template) => (
                    <div
                      key={template.id}
                      className={`p-4 ${darkMode ? 'bg-gray-700' : 'bg-slate-50'} rounded-lg border-2 ${darkMode ? 'border-gray-600' : 'border-slate-200'} hover:border-blue-400 transition-all cursor-pointer`}
                      onClick={() => chargerTemplate(template)}
                    >
                      <h4 className={`font-bold ${textClass} mb-2 flex items-center gap-2`}>
                        {template.name}
                      </h4>
                      <p className={`text-sm ${textSecondary} mb-3`}>
                        {template.description}
                      </p>
                      <div className="flex items-center justify-between">
                        <span className={`text-xs ${textSecondary}`}>
                          {Object.keys(template.selections).length} termes
                        </span>
                        <button
                          className="px-3 py-1 bg-blue-500 hover:bg-blue-600 text-white text-sm rounded-lg transition-colors"
                        >
                          Charger
                        </button>
                      </div>
                    </div>
                  ))}
                </div>
              </div>
            </div>
          </div>
        )}
        
        {/* PROJETS MODAL */}
        {showProjects && (
          <div className="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 p-4">
            <div className={`${cardBg} rounded-lg shadow-xl max-w-4xl w-full max-h-[80vh] overflow-hidden`}>
              <div className={`p-6 border-b ${borderClass}`}>
                <div className="flex items-center justify-between">
                  <h3 className={`text-xl font-bold ${textClass} flex items-center gap-2`}>
                    <FolderOpen size={24} />
                    💾 Mes Projets
                  </h3>
                  <button
                    onClick={() => setShowProjects(false)}
                    className="text-gray-400 hover:text-gray-600"
                  >
                    <X size={24} />
                  </button>
                </div>
              </div>
              
              <div className="p-6 overflow-y-auto max-h-[60vh]">
                {/* Sauvegarder nouveau projet */}
                <div className={`p-4 ${darkMode ? 'bg-gray-700' : 'bg-blue-50'} rounded-lg mb-6`}>
                  <h4 className={`font-semibold ${textClass} mb-3`}>
                    Sauvegarder le projet actuel
                  </h4>
                  <div className="flex gap-2">
                    <input
                      type="text"
                      placeholder="Nom du projet..."
                      value={projectName}
                      onChange={(e) => setProjectName(e.target.value)}
                      className={`flex-1 px-3 py-2 ${darkMode ? 'bg-gray-600 text-gray-100 border-gray-500' : 'bg-white border-slate-300'} border rounded-lg focus:ring-2 focus:ring-blue-500`}
                    />
                    <button
                      onClick={sauvegarderProjet}
                      className="px-4 py-2 bg-blue-500 hover:bg-blue-600 text-white font-semibold rounded-lg transition-colors flex items-center gap-2"
                    >
                      <Save size={18} />
                      Sauvegarder
                    </button>
                  </div>
                </div>
                
                {/* Liste des projets */}
                {savedProjects.length === 0 ? (
                  <p className={textSecondary}>Aucun projet sauvegardé</p>
                ) : (
                  <div className="space-y-3">
                    {savedProjects.map((project) => (
                      <div
                        key={project.id}
                        className={`p-4 ${darkMode ? 'bg-gray-700' : 'bg-slate-50'} rounded-lg flex items-center justify-between`}
                      >
                        <div className="flex-1">
                          <h4 className={`font-semibold ${textClass}`}>
                            {project.name}
                          </h4>
                          <div className={`text-sm ${textSecondary} mt-1`}>
                            {project.nbSelections} sélections • {new Date(project.timestamp).toLocaleDateString('fr-FR')} à {new Date(project.timestamp).toLocaleTimeString('fr-FR', { hour: '2-digit', minute: '2-digit' })}
                          </div>
                        </div>
                        <div className="flex gap-2">
                          <button
                            onClick={() => chargerProjet(project)}
                            className="px-3 py-2 bg-blue-500 hover:bg-blue-600 text-white rounded-lg transition-colors flex items-center gap-2"
                          >
                            <Download size={16} />
                            Charger
                          </button>
                          <button
                            onClick={() => supprimerProjet(project.id)}
                            className="px-3 py-2 bg-red-500 hover:bg-red-600 text-white rounded-lg transition-colors"
                          >
                            <Trash2 size={16} />
                          </button>
                        </div>
                      </div>
                    ))}
                  </div>
                )}
              </div>
            </div>
          </div>
        )}
        
        {/* COLLECTIONS MODAL */}
        {showCollections && (
          <div className="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 p-4">
            <div className={`${cardBg} rounded-lg shadow-xl max-w-4xl w-full max-h-[80vh] overflow-hidden`}>
              <div className={`p-6 border-b ${borderClass}`}>
                <div className="flex items-center justify-between">
                  <h3 className={`text-xl font-bold ${textClass} flex items-center gap-2`}>
                    <Folder size={24} />
                    📁 Mes Collections
                  </h3>
                  <button
                    onClick={() => setShowCollections(false)}
                    className="text-gray-400 hover:text-gray-600"
                  >
                    <X size={24} />
                  </button>
                </div>
              </div>
              
              <div className="p-6 overflow-y-auto max-h-[60vh]">
                {/* Créer nouvelle collection */}
                <div className={`p-4 ${darkMode ? 'bg-gray-700' : 'bg-green-50'} rounded-lg mb-6`}>
                  <h4 className={`font-semibold ${textClass} mb-3`}>
                    Créer une nouvelle collection
                  </h4>
                  <div className="flex gap-2">
                    <input
                      type="text"
                      placeholder="Nom de la collection..."
                      value={newCollectionName}
                      onChange={(e) => setNewCollectionName(e.target.value)}
                      className={`flex-1 px-3 py-2 ${darkMode ? 'bg-gray-600 text-gray-100 border-gray-500' : 'bg-white border-slate-300'} border rounded-lg focus:ring-2 focus:ring-green-500`}
                    />
                    <button
                      onClick={creerCollection}
                      className="px-4 py-2 bg-green-500 hover:bg-green-600 text-white font-semibold rounded-lg transition-colors flex items-center gap-2"
                    >
                      <Plus size={18} />
                      Créer
                    </button>
                  </div>
                </div>
                
                {/* Liste des collections */}
                {collections.length === 0 ? (
                  <p className={textSecondary}>Aucune collection créée</p>
                ) : (
                  <div className="space-y-3">
                    {collections.map((collection) => (
                      <div
                        key={collection.id}
                        className={`p-4 ${darkMode ? 'bg-gray-700' : 'bg-slate-50'} rounded-lg`}
                      >
                        <div className="flex items-center justify-between mb-3">
                          <div className="flex-1">
                            <h4 className={`font-semibold ${textClass} flex items-center gap-2`}>
                              <FolderPlus size={18} />
                              {collection.name}
                            </h4>
                            <div className={`text-sm ${textSecondary} mt-1`}>
                              {collection.termeKeys.length} terme(s)
                            </div>
                          </div>
                          <div className="flex gap-2">
                            <button
                              onClick={() => appliquerCollection(collection)}
                              className="px-3 py-2 bg-green-500 hover:bg-green-600 text-white rounded-lg transition-colors flex items-center gap-2"
                              disabled={collection.termeKeys.length === 0}
                            >
                              <Download size={16} />
                              Appliquer
                            </button>
                            <button
                              onClick={() => supprimerCollection(collection.id)}
                              className="px-3 py-2 bg-red-500 hover:bg-red-600 text-white rounded-lg transition-colors"
                            >
                              <Trash2 size={16} />
                            </button>
                          </div>
                        </div>
                        
                        {/* Liste des termes dans la collection */}
                        {collection.termeNames && collection.termeNames.length > 0 && (
                          <div className={`mt-2 pt-2 border-t ${borderClass}`}>
                            <div className="flex flex-wrap gap-2">
                              {collection.termeNames.map((name, idx) => (
                                <span
                                  key={idx}
                                  className={`px-2 py-1 text-xs ${darkMode ? 'bg-gray-600' : 'bg-white'} rounded-lg flex items-center gap-1`}
                                >
                                  {name}
                                  <button
                                    onClick={() => retirerTermeDeCollection(collection.id, collection.termeKeys[idx])}
                                    className="text-red-500 hover:text-red-700"
                                  >
                                    <X size={12} />
                                  </button>
                                </span>
                              ))}
                            </div>
                          </div>
                        )}
                      </div>
                    ))}
                  </div>
                )}
              </div>
            </div>
          </div>
        )}
        
        {/* VARIATIONS MODAL */}
        {showVariations && (
          <div className="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50 p-4">
            <div className={`${cardBg} rounded-lg shadow-xl max-w-4xl w-full max-h-[80vh] overflow-hidden`}>
              <div className={`p-6 border-b ${borderClass}`}>
                <div className="flex items-center justify-between">
                  <h3 className={`text-xl font-bold ${textClass} flex items-center gap-2`}>
                    <Shuffle size={24} />
                    🎲 Variations du Prompt
                  </h3>
                  <button
                    onClick={() => setShowVariations(false)}
                    className="text-gray-400 hover:text-gray-600"
                  >
                    <X size={24} />
                  </button>
                </div>
              </div>
              
              <div className="p-6 overflow-y-auto max-h-[60vh]">
                <div className="space-y-3">
                  {variations.map((variation, index) => (
                    <div
                      key={index}
                      className={`p-4 ${darkMode ? 'bg-gray-700' : 'bg-slate-50'} rounded-lg flex items-start gap-3`}
                    >
                      <span className={`font-bold ${textSecondary} min-w-[2rem] mt-1`}>
                        #{index + 1}
                      </span>
                      <p className={`flex-1 ${textClass} text-sm font-mono`}>{variation}</p>
                      <button
                        onClick={() => copierVariation(variation, index)}
                        className={`px-3 py-2 ${
                          copiedVariation === index ? 'bg-green-500' : 'bg-blue-500 hover:bg-blue-600'
                        } text-white rounded-lg transition-colors flex items-center gap-2`}
                      >
                        {copiedVariation === index ? (
                          <>
                            <Check size={16} />
                            Copié
                          </>
                        ) : (
                          <>
                            <Copy size={16} />
                            Copier
                          </>
                        )}
                      </button>
                    </div>
                  ))}
                </div>
                
                <button
                  onClick={genererVariations}
                  className="w-full mt-4 px-4 py-3 bg-purple-500 hover:bg-purple-600 text-white font-semibold rounded-lg transition-colors flex items-center justify-center gap-2"
                >
                  <Shuffle size={20} />
                  Régénérer les variations
                </button>
              </div>
            </div>
          </div>
        )}
        
        {/* INTERFACE D'AIDE - RUBRIQUES */}
        {aideActive && filteredStructure && (
          <div className="space-y-6">
            {Object.entries(filteredStructure).map(([rubriqueId, rubriqueData]) => {
              const color = getCategoryColor(rubriqueId);
              const icon = getCategoryIcon(rubriqueId, rubriqueData.nom);
              
              return (
                <div
                  key={rubriqueId}
                  className={`${cardBg} rounded-lg shadow-md border-l-4 border-${color}-500 overflow-hidden ${darkMode ? 'border-gray-700' : ''}`}
                >
                  <div className={`bg-gradient-to-r from-${color}-50 to-${color}-100 ${darkMode ? `bg-${color}-900 bg-opacity-20` : ''} p-4 border-b ${borderClass}`}>
                    <h2 className={`text-xl md:text-2xl font-bold ${textClass} flex items-center gap-2`}>
                      <span className="text-2xl">{icon}</span>
                      {rubriqueData.romanId || rubriqueId}. {rubriqueData.nom}
                    </h2>
                  </div>
                  
                  <div className="p-4 space-y-4">
                    {Object.entries(rubriqueData.sous_rubriques).map(([sousId, sousData]) => {
                      const sectionKey = `${rubriqueId}_${sousId}`;
                      const isExpanded = expandedSections[sectionKey];
                      
                      return (
                        <div
                          key={sectionKey}
                          className={`border ${borderClass} rounded-lg overflow-hidden`}
                        >
                          <button
                            onClick={() => toggleSection(sectionKey)}
                            className={`w-full ${darkMode ? 'bg-gray-700 hover:bg-gray-600' : 'bg-slate-50 hover:bg-slate-100'} p-4 flex items-center justify-between transition-colors`}
                          >
                            <span className={`font-semibold ${textClass} text-left`}>
                              {sousId}. {sousData.nom}
                            </span>
                            <div className="flex items-center gap-2">
                              <span className={`text-xs ${textSecondary}`}>
                                {sousData.termes.length} termes
                              </span>
                              {isExpanded ? (
                                <ChevronUp size={20} className={textSecondary} />
                              ) : (
                                <ChevronDown size={20} className={textSecondary} />
                              )}
                            </div>
                          </button>
                          
                          {isExpanded && (
                            <div className={`p-4 ${darkMode ? 'bg-gray-800' : 'bg-white'} ${viewMode === 'grid' ? 'grid grid-cols-1 md:grid-cols-2 gap-3' : 'space-y-3'}`}>
                              {sousData.termes.map((terme, index) => {
                                const termeKey = `${sectionKey}_${index}`;
                                const isSelected = selections[termeKey] === terme.nom;
                                const isFavori = favoris[termeKey];
                                
                                return (
                                  <div
                                    key={termeKey}
                                    className={`p-3 rounded-lg transition-all ${
                                      isSelected
                                        ? `bg-${color}-50 border-2 border-${color}-300 ${darkMode ? 'bg-opacity-20' : ''}`
                                        : `${darkMode ? 'bg-gray-700' : 'bg-slate-50'} border border-transparent hover:border-${color}-200`
                                    }`}
                                  >
                                    <div className="flex items-start gap-2 mb-2">
                                      <input
                                        type="checkbox"
                                        checked={isSelected}
                                        onChange={(e) => handleSelectionChange(termeKey, terme.nom, e.target.checked)}
                                        className={`mt-1 w-4 h-4 text-${color}-600 rounded focus:ring-2 focus:ring-${color}-500`}
                                      />
                                      <div className="flex-1">
                                        <div className="flex items-center justify-between">
                                          <span className={`font-medium ${textClass} text-sm`}>
                                            {terme.id}. {terme.nom}
                                          </span>
                                          <div className="flex items-center gap-1">
                                            {collections.length > 0 && (
                                              <div className="relative group">
                                                <button
                                                  className="text-gray-400 hover:text-green-500 transition-colors"
                                                  title="Ajouter à une collection"
                                                >
                                                  <FolderPlus size={16} />
                                                </button>
                                                <div className="hidden group-hover:block absolute right-0 top-6 z-30 bg-white dark:bg-gray-800 border border-gray-300 dark:border-gray-600 rounded-lg shadow-lg min-w-[150px]">
                                                  {collections.map(col => (
                                                    <button
                                                      key={col.id}
                                                      onClick={(e) => {
                                                        e.stopPropagation();
                                                        ajouterTermeACollection(col.id, termeKey, terme.nom);
                                                      }}
                                                      className={`w-full text-left px-3 py-2 text-sm ${darkMode ? 'hover:bg-gray-700' : 'hover:bg-gray-100'} ${textClass}`}
                                                    >
                                                      {col.name}
                                                    </button>
                                                  ))}
                                                </div>
                                              </div>
                                            )}
                                            <button
                                              onClick={() => toggleFavori(termeKey)}
                                              className={`transition-colors ${
                                                isFavori ? 'text-yellow-500' : 'text-gray-300 hover:text-yellow-500'
                                              }`}
                                              title={isFavori ? 'Retirer des favoris' : 'Ajouter aux favoris'}
                                            >
                                              <Star size={16} className={isFavori ? 'fill-current' : ''} />
                                            </button>
                                          </div>
                                        </div>
                                        {terme.description && (
                                          <p className={`text-xs ${textSecondary} mt-1 leading-relaxed`}>
                                            💬 {terme.description}
                                          </p>
                                        )}
                                      </div>
                                    </div>
                                    
                                    {isSelected && (
                                      <div className="mt-2 pt-2 border-t border-slate-200">
                                        <div className="flex items-center gap-2">
                                          <span className={`text-xs font-medium ${textSecondary}`}>
                                            Priorité:
                                          </span>
                                          <input
                                            type="number"
                                            min="1"
                                            max={Math.max(nbSelections, 1)}
                                            value={poids[termeKey] || nbSelections}
                                            onChange={(e) => handlePoidsChange(termeKey, e.target.value)}
                                            className={`w-16 px-2 py-1 text-sm border ${darkMode ? 'bg-gray-600 border-gray-500 text-gray-100' : 'bg-white border-slate-300'} rounded focus:ring-2 focus:ring-${color}-500`}
                                          />
                                          <div className="flex-1 flex items-center gap-1">
                                            {[1, 2, 3, 4, 5].map(n => (
                                              <div
                                                key={n}
                                                className={`w-2 h-2 rounded-full ${
                                                  n <= (poids[termeKey] || nbSelections)
                                                    ? `bg-${color}-500`
                                                    : `${darkMode ? 'bg-gray-600' : 'bg-slate-200'}`
                                                }`}
                                              />
                                            ))}
                                          </div>
                                        </div>
                                      </div>
                                    )}
                                  </div>
                                );
                              })}
                            </div>
                          )}
                        </div>
                      );
                    })}
                  </div>
                </div>
              );
            })}
            
            {/* BOUTON GÉNÉRATION STICKY */}
            {nbSelections > 0 && (
              <div className="sticky bottom-4 z-10 flex justify-center">
                <button
                  onClick={genererPrompt}
                  disabled={!poidsValides}
                  className={`bg-gradient-to-r from-green-500 to-emerald-500 hover:from-green-600 hover:to-emerald-600 disabled:from-slate-300 disabled:to-slate-400 text-white font-bold py-4 px-8 rounded-lg shadow-2xl flex items-center gap-3 transform transition-all ${
                    poidsValides ? 'hover:scale-105' : 'opacity-50 cursor-not-allowed'
                  }`}
                >
                  <Sparkles size={24} />
                  Générer le Prompt ({nbSelections})
                </button>
              </div>
            )}
            
            {/* PROMPT GÉNÉRÉ */}
            {promptGenere && (
              <div className={`${cardBg} rounded-lg p-6 border-l-4 border-emerald-500 shadow-xl ${darkMode ? 'border-gray-700' : ''}`}>
                <h3 className={`text-xl font-bold ${textClass} mb-3 flex items-center gap-2`}>
                  <Sparkles className="text-emerald-500" />
                  Prompt Généré
                </h3>
                <div className={`${darkMode ? 'bg-gray-700' : 'bg-white'} rounded-lg p-4 font-mono text-sm break-words ${textClass} border ${borderClass} mb-4`}>
                  {promptGenere}
                </div>
                <div className="flex flex-wrap gap-2">
                  <button
                    onClick={copierPrompt}
                    className={`flex items-center gap-2 px-4 py-2 ${
                      copied ? 'bg-green-500' : 'bg-slate-600 hover:bg-slate-700'
                    } text-white font-semibold rounded-lg transition-all`}
                  >
                    {copied ? (
                      <>
                        <Check size={18} />
                        Copié !
                      </>
                    ) : (
                      <>
                        <Copy size={18} />
                        Copier
                      </>
                    )}
                  </button>
                  <button
                    onClick={genererVariations}
                    className="flex items-center gap-2 px-4 py-2 bg-purple-600 hover:bg-purple-700 text-white font-semibold rounded-lg transition-colors"
                  >
                    <Shuffle size={18} />
                    Générer 5 variantes
                  </button>
                  <button
                    onClick={exporterPrompt}
                    className="flex items-center gap-2 px-4 py-2 bg-blue-600 hover:bg-blue-700 text-white font-semibold rounded-lg transition-colors"
                  >
                    <Save size={18} />
                    Exporter
                  </button>
                  <button
                    onClick={() => {
                      const shareText = `Prompt Midjourney : ${promptGenere}`;
                      if (navigator.share) {
                        navigator.share({ text: shareText });
                      } else {
                        navigator.clipboard.writeText(shareText);
                        alert('Lien copié !');
                      }
                    }}
                    className="flex items-center gap-2 px-4 py-2 bg-indigo-600 hover:bg-indigo-700 text-white font-semibold rounded-lg transition-colors"
                  >
                    <Share2 size={18} />
                    Partager
                  </button>
                </div>
              </div>
            )}
          </div>
        )}
        
        {/* INSTRUCTIONS */}
        {!aideActive && !loading && (
          <div className={`${cardBg} rounded-lg shadow-md p-6 ${darkMode ? 'border border-gray-700' : ''}`}>
            <h3 className={`text-xl font-bold ${textClass} mb-4 flex items-center gap-2`}>
              <Settings size={24} />
              📖 Instructions
            </h3>
            <ol className={`space-y-2 ${textSecondary}`}>
              <li><strong>1.</strong> Chargez votre fichier (TXT, DOCX ou PDF)</li>
              <li><strong>2.</strong> Cliquez sur "Lancer l'aide"</li>
              <li><strong>3.</strong> Utilisez la recherche pour trouver des termes</li>
              <li><strong>4.</strong> Cochez les termes désirés (★ pour les favoris)</li>
              <li><strong>5.</strong> Réorganisez les priorités par glisser-déposer</li>
              <li><strong>6.</strong> Prévisualisez le prompt en temps réel</li>
              <li><strong>7.</strong> Générez et partagez votre prompt !</li>
            </ol>
            
            <div className="mt-6 p-4 bg-blue-50 rounded-lg border border-blue-200">
              <p className={`text-sm ${textClass}`}>
                <strong>💡 Nouveautés :</strong>
              </p>
              <ul className={`text-sm ${textSecondary} mt-2 space-y-1`}>
                <li>🔍 Recherche instantanée</li>
                <li>⋮⋮ Glisser-déposer pour réorganiser</li>
                <li>⭐ Système de favoris</li>
                <li>📊 Statistiques d'utilisation</li>
                <li>🌙 Mode sombre</li>
                <li>📜 Historique des 10 derniers prompts</li>
                <li>👁️ Prévisualisation en temps réel</li>
                <li>💾 Export multi-format</li>
                <li>📚 Templates par style (5 prédéfinis)</li>
                <li>💾 Système de projets sauvegardés</li>
                <li>🎲 Générateur de variantes automatiques</li>
                <li>📁 Collections personnalisées de termes</li>
              </ul>
            </div>
          </div>
        )}
      </div>
    </div>
  );
}
