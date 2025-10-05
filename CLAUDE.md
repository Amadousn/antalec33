# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Site vitrine pour une entreprise d'électricité générale offrant les services suivants :
- Électricité générale
- Interphone / Portier
- Contrôle d'accès
- Vidéo surveillance
- Réception terrestre
- Réception collective / satellites
- TV / Électroménager

## Development Commands

```bash
npm install         # Install dependencies
npm run dev         # Start dev server at localhost:4321
npm run build       # Build for production to ./dist/
npm run preview     # Preview production build locally
```

## Architecture Overview

### Tech Stack
- **Astro 5.0+** - Static site generator avec architecture basée sur les composants
- **Tailwind CSS 3.0+** - Framework CSS utility-first
- **TypeScript** - Pour les props des composants et scripts côté client

### Structure des composants principaux

#### Layout (`src/layouts/Layout.astro`)
- Template HTML principal
- Import de global.css avec les directives Tailwind
- Structure de base pour toutes les pages

#### Header (`src/components/Header.astro`)
- Navigation principale avec logo entreprise
- Menu responsive mobile
- Liens vers les sections services

#### Hero (`src/components/Hero.astro`)
- Section d'accueil avec présentation de l'entreprise
- Images et message d'accroche

#### Footer (`src/components/Footer.astro`)
- Informations de contact
- Horaires d'ouverture
- Zone d'intervention
- Liens réseaux sociaux

### Structure des pages

```
src/pages/
├── index.astro              # Page d'accueil avec présentation des services
├── services/                # Pages détaillées des services (si nécessaire)
├── contact.astro           # Page de contact
└── devis.astro             # Page de demande de devis
```

### Services proposés
1. **Électricité générale** - Installation, dépannage, mise aux normes
2. **Interphone / Portier** - Installation et maintenance
3. **Contrôle d'accès** - Systèmes de sécurité
4. **Vidéo surveillance** - Installation de caméras et systèmes
5. **Réception terrestre** - Antennes TV
6. **Réception collective / satellites** - Installations collectives
7. **TV / Électroménager** - Vente et installation

### Patterns de style
- **Couleurs professionnelles** : Bleu électrique, gris, blanc
- **Design moderne et épuré** 
- **Cards pour les services** avec icônes et descriptions
- **Responsive** : Mobile-first avec Tailwind

### Notes importantes
- Site en français
- Focus sur la conversion (demande de devis, contact)
- Mise en avant des certifications et garanties
- Zone d'intervention à définir
- Numéro de téléphone et email en évidence