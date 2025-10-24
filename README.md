# 🎨 Intello Agency — Site Vitrine Agence Créative

[![Statut](https://img.shields.io/badge/statut-prototype-orange?style=flat-square)](https://github.com/intello-agence)
[![Licence](https://img.shields.io/badge/licence-MIT-blue?style=flat-square)](./LICENSE)
[![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)](https://developer.mozilla.org/fr/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)](https://developer.mozilla.org/fr/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)](https://developer.mozilla.org/fr/docs/Web/JavaScript)

> **Prototype premium de site vitrine pour agence créative**  
> Design moderne, portfolio projets, études de cas, formulaire contact validé

---

## 📋 Vue d'ensemble

**Intello Agency** est un prototype de site vitrine pour agence digitale créative. Il démontre une expérience utilisateur élégante avec :

- 🎨 **Design glassmorphism** violet/cyan moderne
- 📱 **Responsive** (mobile-first)
- ♿ **Accessibilité WCAG 2.1 AA** (ARIA, focus-visible, skip link, sr-only)
- 🔒 **Sécurité** (validation stricte, escapeHTML, pas de eval)
- 🖼️ **Portfolio** : 3 projets récents avec vignettes
- 📊 **Études de cas** : métriques clients
- 👥 **Team** : présentation équipe
- 📨 **Contact** : formulaire validation complète

---

## ✨ Fonctionnalités

### 🏠 Hero Section

#### Présentation agence
- **Titre impactant** : "Nous concevons des expériences numériques mémorables"
- **Baseline** : Studio full‑stack — design produit, interfaces web rapides et prototypes interactifs
- **2 CTA** :
  - 💬 Discuter d'un projet → scroll to contact
  - 📂 Voir le portfolio → scroll to portfolio

#### Services (4 features)
- **UX** : Design centré utilisateur (Ateliers, wireframes, prototypes)
- **DEV** : Front-end moderne (React, Vite, performance)
- **BR** : Branding & contenu (Identité, copy, assets)
- **QA** : Tests & déploiement (CI, monitoring, analytics)

#### Projet en vedette
- **Card prévisualisation** : Fintech Dashboard
- **Métriques** :
  - Utilisateurs : 18.4k
  - Taux conversion : 4.2%
- **Lien** : vers prototype interactif

---

### 📂 Portfolio

#### 3 projets récents
1. **Fintech Dashboard** (Prototype)
   - Tableau de bord analytique pour institutions financières
   - Image : unsplash finance

2. **E‑commerce UX** (Design)
   - Refonte parcours client & fiche produit optimisée
   - Image : unsplash team

3. **Plateforme santé** (Prototype)
   - Application patient & dashboard clinicien
   - Image : unsplash coding

#### Interactions
- **Hover** : translateY(-6px) + shadow
- **Cliquable** : cards avec cursor pointer
- **Tag** : badge violet (Prototype, Design)

---

### 📊 Études de cas

#### 2 cas clients
1. **ShopBoost — e‑commerce**
   - Résultat : +32% CA après refonte UX
   - Services : Design • Dev

2. **MediCare — Health App**
   - Résultat : Prototype de monitoring temps réel
   - Services : Prototype

#### Layout
- Liste verticale
- Cards glassmorphism
- Hover : background highlight

---

### 👥 Team & Contact

#### Équipe (3 membres)
- **Alice** (Lead Design) — Avatar AL
- **Boubacar** (Dev Front) — Avatar BM
- **Chloé** (Product) — Avatar CT

#### Pourquoi nous ?
Texte argumentaire :
- Combinaison stratégie produit, interfaces pixel‑perfect et livrables prêts à tester
- Du prototype click‑through au déploiement production

#### Formulaire contact
- **Champs** :
  - 👤 Nom (min 2, max 100 caractères)
  - 📧 Email (regex validation)
  - 🎯 Type de projet (optionnel, max 100)
  - 💬 Message (min 10, max 1000 caractères)
- **Validation stricte** :
  - Nom min 2 caractères
  - Email format valide
  - Message min 10 caractères
  - Toasts feedback erreur/succès
- **Actions** :
  - 📨 Demander un devis (submit)
  - 👁️ Voir démo (modal)

---

### 🎬 Modal Démo

#### Liens vers prototypes
- **3 prototypes** disponibles :
  - 💰 **Fintech Dashboard** : Analytics financières temps réel
  - 🛒 **E-Commerce Platform** : Boutique en ligne complète
  - 🏥 **Health App** : Suivi patient et gestion médicale
- **Target** : _blank (nouvel onglet)
- **Layout** : liste verticale avec icons
- **Hover** : translateX(4px)

---

## 📸 Screenshots

### Hero & Services

![Hero section](./screenshots/hero_section.png)
*Hero avec présentation, services et projet vedette*

### Portfolio

![Portfolio grid](./screenshots/portfolio_grid.png)
*Grille 3 projets récents avec tags*

### Contact

![Contact form](./screenshots/contact_form.png)
*Formulaire contact + team + pourquoi nous*

### Modal Démo

![Modal démo](./screenshots/demo_modal.png)
*Modal liens vers prototypes interactifs*

### Responsive

![Mobile view](./screenshots/mobile_responsive.png)
*Vue mobile hero + nav*

---

## 🚀 Installation

### Prérequis
- Navigateur moderne (Chrome, Firefox, Safari, Edge)
- Serveur local (pour éviter CORS) ou ouvrir directement `index.html`

### Étapes

```bash
# Cloner le repo
git clone https://github.com/intello-agence/agency-website.git
cd agency-website

# Option 1 : Serveur local Python
python3 -m http.server 8000
# Puis ouvrir http://localhost:8000

# Option 2 : Live Server (VS Code)
# Clic droit sur index.html → "Open with Live Server"

# Option 3 : Ouvrir directement
open index.html
```

### Fichiers principaux
```
agency-website/
├── index.html          # Structure HTML sémantique
├── styles.css          # Design glassmorphism + a11y
├── app.js              # Logique métier (IIFE strict)
├── screenshots/        # Captures d'écran
│   ├── hero_section.png
│   ├── portfolio_grid.png
│   ├── contact_form.png
│   ├── demo_modal.png
│   └── mobile_responsive.png
└── README.md
```

---

## 🏗️ Structure du projet

### HTML (`index.html`)
- **SEO light** : meta robots noindex, description, author
- **Skip link** : `#mainContent` (visible au focus)
- **ARIA** :
  - `role="dialog"` + `aria-modal="true"` sur modal
  - `aria-labelledby` sur sections
  - `role="img"` + `aria-label` sur images background
  - Navigation : `aria-label="Navigation principale"`
- **Formulaires sécurisés** :
  - Labels `for`/`id` associés
  - `autocomplete`, `required`, `minlength`/`maxlength`
  - `novalidate` (validation custom JS)
- **Typographie** : Playfair Display (titres) + Inter (corps)

### CSS (`styles.css`)
- **Variables CSS** (`:root`) : palette violet/cyan créative
- **Utilitaires a11y** :
  - `.skip-link` (visible au focus)
  - `.sr-only` (screen reader only)
  - `*:focus-visible` (outline accent)
  - States `:disabled`
- **Responsive** :
  - Breakpoints : 1024px, 768px, 600px
  - Hero-grid : 1fr 420px → 1fr mobile
  - Portfolio-grid : 3 cols → 2 cols → 1 col
  - Contact-grid : 1fr 400px → 1fr mobile
- **Performance** :
  - `will-change` sur `.toast`, `.modal.active`
  - `@media (prefers-reduced-motion: reduce)`
- **Animations** :
  - `@keyframes slideIn` : toasts (0.3s)
  - Hover : translateY(-6px) portfolio cards

### JavaScript (`app.js`)
- **IIFE** + `'use strict'`
- **State centralisé** : scrollY
- **Helpers** :
  - `escapeHTML()` : protection XSS sur toutes injections
  - `debounce()` : optimisation (standard Intello)
  - `showToast()` : notifications accessibles (aria-live)
  - `scrollToSection()` : smooth scroll navigation
- **Modals** :
  - Overlay cliquable
  - Fermeture ESC
  - `hidden` + `.active` (transitions CSS)
- **Validation formulaire** :
  - Nom : min 2 caractères
  - Email : regex standard `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`
  - Message : min 10 caractères
  - Toasts feedback erreur/succès
- **Navigation** :
  - Scroll smooth vers sections
  - Header sticky avec class `.scrolled` (scrollY > 50px)

---

## 🎨 Design System

### Palette de couleurs
| Variable          | Valeur                   | Usage                     |
|-------------------|--------------------------|---------------------------|
| `--bg-start`      | `#031028`                | Fond dégradé haut         |
| `--bg-end`        | `#071033`                | Fond dégradé bas          |
| `--surface`       | `rgba(255,255,255,0.04)` | Cartes glassmorphism      |
| `--surface-2`     | `rgba(255,255,255,0.06)` | Hover surfaces            |
| `--border`        | `rgba(255,255,255,0.08)` | Bordures subtiles         |
| `--text`          | `#eef6ff`                | Texte principal           |
| `--muted`         | `rgba(255,255,255,0.72)` | Texte secondaire          |
| `--accent`        | `#7c3aed`                | Violet principal (CTA)    |
| `--accent-2`      | `#06b6d4`                | Cyan highlights           |
| `--accent-gradient` | `linear-gradient(135deg, #7c3aed, #06b6d4)` | Dégradés |
| `--success`       | `#22c55e`                | Toasts succès             |
| `--danger`        | `#ef4444`                | Erreurs                   |
| `--warning`       | `#f97316`                | Alertes                   |
| `--info`          | `#06b6d4`                | Informations              |

### Typographie
- **Font principale** : Inter, system-ui fallback
- **Font titres** : Playfair Display, Georgia fallback
- **Titres** : 700-800 (bold/black), letterspacing ajusté
- **Corps** : 14px/1.5, antialiased
- **Hiérarchie** : h1 (28-42px clamp) → h2 (28px) → h3 (22px)

### Espacements
- Container : `max-width: 1200px`, `padding: 0 24px`
- Sections : `margin-bottom: 64px`
- Grilles : `gap: 20px` (portfolio), `gap: 14px` (features)

### Effets
- **Glassmorphism** : `backdrop-filter: blur(12px)` + surfaces rgba
- **Box-shadow** : `0 12px 40px rgba(2,6,23,0.6)` sur cards
- **Hover** : `translateY(-6px)` portfolio cards
- **Transitions** : `0.2s ease` (défaut), `0.3s` modals

---

## 🛠️ Stack Technique

| Technologie  | Version | Rôle                          |
|--------------|---------|-------------------------------|
| **HTML5**    | —       | Structure sémantique          |
| **CSS3**     | —       | Design glassmorphism          |
| **JavaScript**| ES6    | Logique métier (Vanilla)      |

### Fonts
```html
<!-- Google Fonts -->
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@300;400;600;800&family=Playfair+Display:wght@600;700&display=swap" rel="stylesheet" />
```

---

## ⚡ Performance

### Optimisations appliquées
- ✅ **Scripts defer** : pas de libs externes (Vanilla JS pur)
- ✅ **will-change** sur animations intensives (toasts, modals)
- ✅ **GPU acceleration** : `translateY`, `opacity` sur animations
- ✅ **Reduced motion** : `@media (prefers-reduced-motion)` → annule animations
- ✅ **Images optimisées** : Unsplash avec paramètres `auto=format&fit=crop&w=1200&q=60`

### Metrics estimées
- **First Paint** : < 0.5s (pas de libs)
- **Interactive** : < 1.0s
- **Taille totale** : ~28 Ko (HTML+CSS+JS)

---

## 🔒 Sécurité & Accessibilité

### Sécurité
- ✅ **escapeHTML()** sur toutes les injections `innerHTML`
- ✅ **Pas de `eval()` / `Function()`**
- ✅ **Validation stricte** :
  - Email : regex standard `/^[^\s@]+@[^\s@]+\.[^\s@]+$/`
  - Nom : min 2 caractères, max 100
  - Message : min 10 caractères, max 1000
- ✅ **Pattern HTML5** sur inputs (`type="email"`, `type="text"`)
- ✅ **Données fictives** côté client (pas de backend)

### Accessibilité (WCAG 2.1 AA)
- ✅ **Skip link** visible au focus (`#mainContent`)
- ✅ **ARIA complet** :
  - Modal : `role="dialog"`, `aria-modal="true"`, `aria-labelledby`
  - Navigation : `aria-label="Navigation principale"`
  - Images background : `role="img"`, `aria-label`
  - Toasts : `role="status"`, `aria-live="polite"`
- ✅ **Focus-visible** : outline 2px accent sur tous les interactifs
- ✅ **Hiérarchie titres** : h1 unique → h2 (sections) → h3 (subsections)
- ✅ **Labels associés** : `for`/`id` sur tous les inputs
- ✅ **Keyboard navigation** :
  - ESC ferme modal
  - Tab sur tous les interactifs
  - Enter sur liens/boutons
- ✅ **States disabled** visuels (opacity 0.5, cursor not-allowed)
- ✅ **Screen reader only** : `.sr-only` pour contexte

---

## 🧪 Tests manuels

### Checklist fonctionnelle
- [ ] **Navigation** :
  - [ ] Btn "Voir portfolio" → scroll to #portfolio
  - [ ] Btn "Discuter projet" → scroll to #contact
  - [ ] Header sticky après scroll 50px
- [ ] **Portfolio** : hover cards → translateY(-6px)
- [ ] **Formulaire contact** :
  - [ ] Nom vide → toast erreur
  - [ ] Email invalide → toast erreur
  - [ ] Message < 10 caractères → toast erreur
  - [ ] Formulaire valide → toast succès + reset
- [ ] **Modal démo** :
  - [ ] Btn "Voir démo" → modal s'ouvre
  - [ ] 3 liens prototypes affichés
  - [ ] Overlay click → ferme
  - [ ] ESC → ferme
- [ ] **Toasts** : disparaissent après 3.5s

### Checklist responsive
- [ ] **Mobile (375px)** : grille 1 col, nav wrap
- [ ] **Tablet (768px)** : portfolio 2 cols, team 2 cols
- [ ] **Desktop (1280px+)** : layout optimal

### Checklist accessibilité
- [ ] **Tab** : navigation complète au clavier
- [ ] **Skip link** : focus → visible, Enter → scroll au contenu
- [ ] **Lecteur d'écran** : ARIA annonce modal, toasts
- [ ] **Focus-visible** : outline violet visible partout
- [ ] **Réduit mouvement** : animations désactivées si préférence OS

---

## 🐛 Limitations & Roadmap

### Limitations actuelles
- ❌ **Pas de backend** : formulaire non persisté
- ❌ **Pas d'email** : simulation uniquement
- ❌ **Portfolio statique** : 3 projets fictifs
- ❌ **Pas de blog** : section à ajouter

### Roadmap V2
- 🔜 **Backend** : Node.js + MongoDB pour contacts
- 🔜 **Email** : SendGrid pour notifications
- 🔜 **CMS headless** : Strapi pour gérer portfolio
- 🔜 **Blog** : section articles/actualités
- 🔜 **Multi-langues** : FR/EN (i18n)
- 🔜 **Analytics** : Google Analytics 4
- 🔜 **Chat** : widget support client (Intercom)

---

## 👨‍💻 Auteur

**Patrick Junior Samba Ntadi**  
Fondateur & Lead Developer @ [Intello](https://github.com/intello-agence)

- 🌐 Portfolio : *(à venir)*
- 💼 LinkedIn : *(à ajouter)*
- 📧 Email : *(intellopjsn@gmail.com)*

---

## 📄 Licence

Ce projet est sous licence **MIT**.

```
MIT License

Copyright (c) 2025 Intello — Patrick Junior Samba Ntadi

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
```

---

## 🙏 Crédits

- **Fonts** : Google Fonts (Inter, Playfair Display)
- **Images** : Unsplash (photos libres de droits)
- **Emojis** : Système natif (fallback Unicode)
- **Inspiration UX** : Awwwards, Dribbble, Behance

---

**Conçu par [Intello](https://github.com/intello-agence) | © 2025**

*Prototype de démonstration — Données fictives — Non-indexable*