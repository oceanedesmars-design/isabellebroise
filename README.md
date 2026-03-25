# Isabelle Broise — Site Artiste Peintre

Site web personnel d'Isabelle Broise, artiste peintre à Grenoble.

## Déploiement sur GitHub Pages

### 1. Créer le dépôt

```bash
git init
git add index.html README.md
git commit -m "Initial commit — site Isabelle Broise"
```

### 2. Créer un dépôt GitHub

- Aller sur [github.com/new](https://github.com/new)
- Nommer le dépôt : `isabelle-broise` (ou `votrenom.github.io` pour une URL plus courte)
- Laisser **Public**
- Ne pas initialiser avec README

### 3. Pousser le code

```bash
git remote add origin https://github.com/VOTRE_USERNAME/isabelle-broise.git
git branch -M main
git push -u origin main
```

### 4. Activer GitHub Pages

- Aller dans **Settings → Pages**
- Source : **Deploy from a branch**
- Branch : `main` / `/ (root)`
- Cliquer **Save**

Le site sera disponible en quelques minutes à l'adresse :
`https://VOTRE_USERNAME.github.io/isabelle-broise/`

---

## Personnalisation

### Ajouter de vraies photos

Remplacer les blocs CSS colorés par de vraies images :

```html
<!-- Avant -->
<div class="g-canvas paint-a" style="height:280px"></div>

<!-- Après -->
<img src="images/far-west.jpg" alt="Far West — Acrylique 80×80" style="width:100%;display:block;">
```

Créer un dossier `images/` et y placer les photos.

### Modifier les informations de contact

Dans `index.html`, chercher `06 12 86 25 36` et l'adresse email pour les mettre à jour.

### Modifier les œuvres

Chaque bloc `.g-item` contient :
- `data-cat` : la catégorie (street / voyages / people / interiors / formats)
- `data-title` : le titre affiché dans la lightbox
- La hauteur CSS `style="height:XXXpx"` pour varier le rendu masonry

---

## Structure

```
isabelle-broise/
├── index.html     ← Site complet (fichier unique)
└── README.md      ← Ce fichier
```

Un seul fichier HTML autonome — aucune dépendance locale, aucun build nécessaire.

---

© 2025 Isabelle Broise — Tous droits réservés
