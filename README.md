# La Panthère – version optimisée (SEO, performance, accessibilité)

Site vitrine statique de l'agence de web design « La Panthère » : une page d'accueil et une page de contact. Ce dépôt contient la version retravaillée du site pour le référencement, les performances de chargement et l'accessibilité.

La version de départ, avant optimisation, se trouve dans le dépôt [`test-la-panther`](https://github.com/Oualid-coder/test-la-panther). Les deux dépôts partagent la même structure, les mêmes bibliothèques et les mêmes textes.

## Optimisations par rapport à la version de départ

**Référencement**

- Attribut `lang="fr"` (au lieu de `lang="Default"`).
- Balises `<title>` et `<meta name="description">` renseignées sur les deux pages.
- Suppression des blocs de mots-clés cachés dans la page (texte en 1 px ou de la couleur du fond).
- Titres et citation, auparavant insérés sous forme d'images (`title.png`, `title2.png`, `citation.png`), remplacés par du texte (`<h2>`, `<blockquote>`).
- Page `page2.html` renommée `contact.html`, liens de navigation mis à jour.
- Textes alternatifs des images décrivant leur contenu, à la place de listes de mots-clés.

**Performance**

- Images converties en WebP (les originaux étaient en JPEG, PNG et BMP) : le dossier `img/` passe d'environ 7,7 Mo à 1,6 Mo.
- `.htaccess` : mise en cache navigateur d'un an (`mod_expires`) pour les images, vidéos, polices, CSS, JavaScript et PDF.
- `font-display: swap` sur les polices d'icônes.
- Scripts chargés avec `defer` sur la page de contact.
- Dimensions explicites (`width` / `height`) sur le logo.

**Accessibilité et sémantique**

- Balises sémantiques (`<header>`, `<main>`, `<section>`, `<article>`, `<footer>`) à la place de `<div>`.
- `aria-label` sur la navigation et le pied de page ; libellés textuels sur les liens des réseaux sociaux.
- Indicateur de focus visible au clavier (`:focus-visible`) sur les liens et les boutons.
- Formulaire : `<label for>` reliés aux champs, textes d'aide (`placeholder`) et messages d'erreur affichés en CSS.

**Mesure d'audience**

- Balise Google Analytics (gtag.js) ajoutée sur les deux pages.

## Stack

- HTML5, CSS3
- Bootstrap (CSS et JavaScript), jQuery, et les scripts tiers `blocs.js`, `jquery.touchSwipe.js`, `gmaps.js`, `jqBootstrapValidation.js`, `formHandler.js`
- Polices d'icônes Font Awesome et ET-Line, incluses dans le dépôt
- Un script PHP de traitement du formulaire (`includes/form_1.php`, fonction `mail()`)
- Configuration Apache (`.htaccess`)

## Architecture

```
.
├── index.html            # Page d'accueil
├── contact.html          # Page de contact (formulaire)
├── style.css             # Styles du site
├── .htaccess             # Mise en cache navigateur (Apache, mod_expires)
├── css/                  # Bootstrap, Font Awesome, ET-Line
├── js/                   # jQuery, Bootstrap et scripts tiers
├── fonts/                # Polices d'icônes
├── img/                  # Images (WebP, SVG, PNG)
├── includes/
│   └── form_1.php        # Envoi du formulaire par e-mail
├── node_modules/         # cwebp-bin, encodeur WebP
└── .vscode/settings.json # Port de l'extension Live Server (5501)
```

## Installation

Aucune étape de compilation.

```bash
git clone https://github.com/Oualid-coder/P4_referencementSEO.git
cd P4_referencementSEO
```

## Lancement

Ouvrir `index.html` dans un navigateur, ou servir le dossier avec un serveur statique (par exemple l'extension Live Server de VS Code, réglée sur le port 5501).

Deux éléments ne fonctionnent que sur un hébergement adapté :

- les règles de cache du `.htaccess` nécessitent un serveur Apache avec le module `mod_expires` ;
- `includes/form_1.php` nécessite un serveur PHP capable d'envoyer des e-mails, et l'adresse du destinataire est à y renseigner.

## Limites connues

Le formulaire de contact n'est pas relié au script PHP, et l'agrandissement des photos de la galerie vise les anciens noms de fichiers (`.jpg`, `.bmp`).
