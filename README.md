# Fusion PDF

Un outil minimaliste pour fusionner plusieurs fichiers PDF en un seul, directement dans ton navigateur. Aucune installation, aucun serveur, aucune donnée envoyée en ligne.

---

## Comment l'utiliser

### 1. Ouvrir l'outil

Double-clique sur `index.html` ou ouvre-le dans ton navigateur (`Ctrl+O` / `Cmd+O`).

### 2. Ajouter tes PDF

Deux options :
- **Glisser-déposer** tes fichiers PDF directement dans la zone pointillée
- **Cliquer** sur la zone pour ouvrir le sélecteur de fichiers

Tu peux ajouter plusieurs fichiers d'un coup ou en plusieurs fois.

### 3. Réordonner si besoin

Les fichiers apparaissent dans l'ordre dans lequel tu les as ajoutés, numérotés de 1 à N.

Si tu veux changer l'ordre, **glisse-dépose** un fichier vers le haut ou vers le bas dans la liste.

### 4. Télécharger

Clique sur **"Télécharger le PDF fusionné"**. Le fichier `fusion.pdf` se télécharge automatiquement dans ton navigateur — il contient tous tes PDF dans l'ordre affiché.

---

## Ce qu'il faut savoir

- **Tout se passe dans ton navigateur** — aucun fichier n'est uploadé sur un serveur, tes documents restent privés.
- **PDF protégés par mot de passe** — non supportés, la fusion échouera.
- **Ordre des pages** — les pages de chaque PDF sont ajoutées dans l'ordre du document original.
- **Aucune installation** — le seul prérequis est un navigateur moderne (Chrome, Firefox, Edge, Safari).

---

## Structure du projet

```
add-pdf/
└── index.html   # L'outil complet (HTML + CSS + JS en un seul fichier)
```

La fusion PDF est gérée par [pdf-lib](https://pdf-lib.js.org/), chargée via CDN. Une connexion internet est donc nécessaire au premier chargement.
