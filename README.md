# Portfolio de Nolan Lebeau

Portofolio présentant mon parcours, mes projets et un moyen de me contacter. Réalisé dans le cadre de ma formation en **BTS CIEL** (Cybersécurité, Informatique et réseaux, Électronique) en HTML et CSS, avec un design inspiré d'Apple (effet *Liquid Glass*).

---

## Sommaire

- [Aperçu](#aperçu)
- [Pages du site](#pages-du-site)
- [Arborescence](#arborescence)
- [Technologies utilisées](#technologies-utilisées)
- [Lancer le site](#lancer-le-site)
- [Choix de design](#choix-de-design)
- [Journal de développement](#journal-de-développement)
- [Auteur](#auteur)

---

## Aperçu

Le portfolio est composé de quatre pages reliées entre elles par une barre de navigation :

- une page d'accueil avec une présentation et une fenêtre style macOS ;
- un CV en ligne ;
- une page de réalisations regroupant mes projets ;
- un formulaire de contact.

## Pages du site

| Page | Fichier | Feuille de style | Contenu |
|------|---------|------------------|---------|
| Accueil | `index.html` | `css/styleindex.css` | Photo de profil, présentation et objectifs |
| Mon CV | `cv.html` | `css/stylecv.css` | Motivations, expériences, formations, compétences, informations personnelles |
| Mes projets | `realisations.html` | `css/stylereal.css` | Quatre projets présentés sous forme d'articles |
| Contact | `contact.html` | `css/stylecontact.css` | Formulaire de contact avec validation HTML |

### Projets présentés

1. **Projet Cartes** : page HTML/CSS pour une collection de cartes de Super-Héros.
2. **Mini jeu Snake** : jeu développé en Python en Terminale pour participer à un concours.
3. **Configuration de PDU** : configuration de PDU Eaton G4, mise à jour des firmwares et adressage IP fixe.
4. **Tuto install Python** : vidéo réalisée en groupe expliquant l'installation de Python sur Windows et son ajout au PATH.

### Formulaire de contact

Le formulaire est découpé en trois blocs (`fieldset`) :

- **Identité** : nom, prénom, e-mail, téléphone, date de naissance, code postal, pseudo ;
- **Préférences** : niveau (boutons radio), centres d'intérêt (cases à cocher), objet de la demande (liste déroulante) ;
- **Votre projet** : description (20 caractères minimum), envoi de photos, acceptation du règlement.

La validation s'appuie sur les attributs HTML5 (`required`, `pattern`, `min`, `minlength`, `type="email"`, etc.).

## Arborescence

```
portfolio/
├── index.html
├── cv.html
├── realisations.html
├── contact.html
├── README.md
├── css/
│   ├── styleindex.css
│   ├── stylecv.css
│   ├── stylereal.css
│   └── stylecontact.css
├── img/
│   ├── IconeIt.png        (favicon)
│   ├── fondindex.jpg      (image de fond)
│   ├── profil.png
│   ├── projetcarte.png
│   ├── snakegame.png
│   └── pdueaton.png
└── video/
    └── Video tuto python.mp4
```

## Technologies utilisées

- **HTML** : structure sémantique (`header`, `nav`, `main`, `section`, `article`, `footer`), formulaires, balise `video`
- **CSS** :
  - mise en page avec **Flexbox** ;
  - effet verre dépoli avec `backdrop-filter: blur(20px)` ;
  - texte en dégradé avec `background-clip: text` ;
  - **media queries** pour l'adaptation aux écrans plus petits (tablette et mobile) ;
  - pseudo-classes modernes pour le formulaire : `:user-valid`, `:user-invalid` et `:has()`.

## Lancer le site

Aucune installation n'est nécessaire.

1. Récupérer le dossier du projet.
2. Ouvrir `index.html` dans un navigateur web.
3. Naviguer grâce au menu.

## Choix de design

Thème inspiré d'Apple avec l'effet *Liquid Glass* :

```css
font-family: -apple-system, BlinkMacSystemFont, "SF Pro Display", "Segoe UI", Arial, sans-serif;

background: linear-gradient(90deg, white, #9ec5ff);
-webkit-background-clip: text;
background-clip: text;
color: transparent;
```

La page d'accueil reprend l'esprit d'une fenêtre macOS :

```html
<section class="fenetre">
    <div class="barre">
        <span class="point rouge"></span>
        <span class="point jaune"></span>
        <span class="point vert"></span>
    </div>
    <div class="contenu">...</div>
</section>
```

### Palette et base commune

Les quatre feuilles de style partagent le même socle (`body`, `header`, `nav`, `footer`) :

| Élément | Valeur |
|---------|--------|
| Fond de page | `#0b0d17` avec l'image `img/fondindex.jpg` (fixe, `cover`) |
| Texte | blanc |
| Titre `h1` | dégradé `white` vers `#9ec5ff` |
| Accroche | `#64d2ff` |
| Cartes et menu | `rgba(255, 255, 255, 0.08)` avec flou, bordure `rgba(255, 255, 255, 0.15)` et ombre portée |

### Particularités de chaque feuille de style

| Fichier | Particularités |
|---------|----------------|
| `styleindex.css` | Photo de profil ronde (200 × 200 px, `border-radius: 50%`), fenêtre `.fenetre` de 600 px max avec barre et trois points rouge, jaune et vert |
| `stylecv.css` | Sections en cartes de 75 % de la largeur, titre à gauche séparé du contenu par un filet, tableau de compétences centré, version empilée sous 1024 px |
| `stylereal.css` | Grille de projets en Flexbox (2 colonnes, `calc(50% - 10px)`), passage en 1 colonne sous 1024 px |
| `stylecontact.css` | Retour visuel de validation (bordure verte si valide, rouge si invalide), astérisque `*` automatique devant les champs obligatoires, champs transparents avec texte blanc |

### Adaptation aux écrans

- Sous **1024 px** : les sections du CV et les articles des projets passent en colonne et occupent toute la largeur.
- En **orientation portrait** : une classe `.fond` permet d'afficher l'image de fond en plein écran.

## Journal de développement

### Arborescence
- Création de l'arborescence réglementaire.

### Recherches
- Recherche d'exemples de portfolios pour trouver une structure.
- Choix d'un thème dans le style Apple avec Liquid Glass.

### Code HTML de l'index
- Codage de `index.html` (page d'accueil).
- Recherche des codes HTML et CSS pour le style Apple.
- Ajout d'une barre de navigation style Apple.
- Liaison des pages index, CV, réalisations et contact.

### Mise en forme CSS
- Mise en forme Apple avec Liquid Glass.
- Fond de page en accord avec la thématique.
- Calibrage des éléments (`header`, `nav`, classes).

### Code HTML de réalisations
- Codage de `realisations.html` pour présenter mes projets personnels.
- Même mise en forme que la page d'accueil.
- Séparation de la page en 4 articles :

  ```html
  <article class="article">
      <h2>Configuration de PDU</h2>
      <img src="img/pdueaton.png" alt="Config_PDU">
      <p>Description du projet : Configuration de PDU Eaton G4, avec amélioration des Firmwares + adressage d'IP fixe</p>
  </article>
  ```

### CSS de réalisations
- Conservation du style du `body` de l'index.
- Création d'une section distincte pour chaque projet.

### Pages CV et contact
- Création du CV (motivations, expériences, formations, tableau de compétences).
- Création du formulaire de contact avec validation HTML5.
- Mise en forme du CV en cartes et du formulaire avec retour visuel de validation (`:user-valid` / `:user-invalid`).

### Responsive
- Ajout de media queries (1024 px) pour adapter le CV et les projets aux petits écrans.

## Auteur

**Nolan Lebeau**, étudiant en BTS CIEL, lycée La Providence (Amiens).
