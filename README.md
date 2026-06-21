# 🗺️ InvestMap — Prototype Hackathon

InvestMap est une plateforme d'investissement conçue pour connecter la diaspora marocaine (MRE) avec des porteurs de projets locaux au Maroc. Grâce à une audit IA simulée en temps réel, les investisseurs accèdent à des indicateurs clés (KPIs) de viabilité, de ROI et de risques pour prendre des décisions éclairées.

Ce prototype a été développé en **HTML/CSS/JS pur (Vanilla)** pour garantir une performance maximale, une légèreté absolue et zéro dépendance complexe lors d'une présentation de hackathon.

---

## 🚀 Comment lancer le projet

Le prototype est 100% autonome et ne nécessite **aucune installation de dépendances** (`npm`, `pip`, etc.).

### Option 1 : Double-clic (Le plus simple)
1. Naviguez dans le dossier `investmap`.
2. Double-cliquez sur le fichier **`index.html`** pour l'ouvrir directement dans votre navigateur (Chrome, Edge, Firefox, Safari).

### Option 2 : Serveur local statique (Recommandé pour les animations fluides)
Si vous utilisez un éditeur comme VS Code ou si vous souhaitez un rendu optimal :
- **Avec VS Code** : Installez l'extension **Live Server**, faites un clic droit sur `index.html` et sélectionnez **Open with Live Server**.
- **Avec Python (intégré sur la plupart des machines)** :
  Lancez un terminal dans le dossier `investmap` et tapez :
  ```bash
  python -m http-server 8000
  ```
  Puis ouvrez [http://localhost:8000](http://localhost:8000) dans votre navigateur.
- **Avec Node.js / npx** :
  ```bash
  npx http-server -p 8000
  ```

---

## 🎨 Fonctionnalités & Écrans à Présenter (Pitch Hackathon)

### 1. Dashboard MRE (L'état Avant)
- Connecté en tant que **Karim** (investisseur MRE Premium).
- Une liste de **8 projets en vedette** (scroll horizontal) dans différents secteurs (AgriTech, Énergie, CleanTech, etc.).
- Si vous changez le profil de Karim en **Freemium** (dans `app.js` en modifiant `tier: "freemium"`), les KPIs sur les cartes de projet se verrouillent automatiquement avec un effet de flou et un cadenas 🔒.

### 2. L'Upload et le Cerveau IA (L'effet Waouh)
- Cliquez sur le bouton **🤖 Lancer l'analyse IA** dans la section IA ou sur **🤖 Analyser avec l'IA** sur n'importe quelle carte de projet.
- **Animation de terminal IA** : Une console noire simule l'audit du Business Plan ligne par ligne avec un effet de machine à écrire, des icônes de chargement dynamiques et une barre de progression.

### 3. Fiche Synthétique Premium (La Révélation)
- Après l'analyse, l'écran descend automatiquement vers la **Fiche Synthétique Premium** (auparavant masquée).
- **KPIs animés** :
  - **Score de viabilité** : Jauge circulaire animée avec un effet de count-up (ex: 82/100).
  - **ROI estimé** et **Marge nette** : Chiffres avec animation de décompte progressive.
  - **Point mort** : Barre de progression temporelle (Timeline).
  - **Alerte IA** : Points de vigilance spécifiques générés pour chaque projet.

### 4. Carte Interactive du Maroc
- Une carte SVG complète avec les **12 régions cliquables** et des pins sur les villes clés (Casa, Rabat, Fès, Agadir, Marrakech, Tanger, Oujda).
- Filtrez les projets par secteur grâce aux boutons de filtre.
- Cliquez sur une ville ou une région pour ouvrir un popup interactif avec les détails clés du projet.
- Le survol des pins affiche le nom des villes en arabe (ex: فاس, أكادير) pour une touche marocaine subtile et moderne.

### 5. La Décision et la Notification (La boucle fermée)
- Cliquez sur **✅ Intéressé** sur la fiche projet.
- Un **Toast notification** s'affiche en haut à droite : *"Amina a été notifiée de votre intérêt !"*.
- La **Vue Porteur de Projet (Amina)** apparaît instantanément plus bas, montrant la notification reçue en temps réel du côté d'Amina.

---

## 🎹 Raccourcis Clavier (Super pour le Pitch de démo !)
- **Touches `1` à `8`** : Déclenche instantanément l'analyse IA sur l'un des 8 projets de la base de données.
- **Touche `Echap`** : Ferme le popup d'information de la carte interactive.

---

## 📂 Structure des fichiers
- **`index.html`** : Contient le squelette complet structuré en 8 sections sémantiques.
- **`style.css`** : Le Design System complet (couleurs bleu corporate + vert tech, variables CSS, composants et toutes les animations fluides).
- **`app.js`** : La base de données mockée de 8 projets et toute la logique d'animation, d'interaction carte, de toast et de count-up.
