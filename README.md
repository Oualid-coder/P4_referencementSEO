# La Panthère – version optimisée (SEO, performance, accessibilité)

Site vitrine statique de l'agence de web design « La Panthère » : une page d'accueil et une page de contact. Ce dépôt contient la version retravaillée du site pour le référencement, les performances de chargement et l'accessibilité.

La version de départ, avant optimisation, se trouve dans le dépôt [`test-la-panther`](https://github.com/Oualid-coder/test-la-panther). Les deux dépôts partagent la même structure, les mêmes bibliothèques et les mêmes textes ; les différences listées ci-dessous sont celles que l'on constate en comparant leurs fichiers.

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
├── node_modules/         # Dépendances npm versionnées (voir « Points à confirmer »)
└── .vscode/settings.json # Port de l'extension Live Server (5501)
```

## Installation

Aucune étape de compilation.

```bash
git clone https://github.com/Oualid-coder/P4_referencementSEO.git
cd P4_referencementSEO
```

## Lancement

Ouvrir `index.html` dans un navigateur, ou servir le dossier avec un serveur statique (le dépôt contient un réglage pour l'extension Live Server de VS Code, port 5501).

Deux éléments ne fonctionnent que sur un hébergement adapté :

- les règles de cache du `.htaccess` nécessitent un serveur Apache avec le module `mod_expires` ;
- `includes/form_1.php` nécessite un serveur PHP capable d'envoyer des e-mails, et l'adresse du destinataire y est encore une valeur d'exemple.

## Tests

Le dépôt ne contient aucun test automatisé, ni rapport d'audit (Lighthouse ou autre).

## Points à confirmer

- Le cadre du projet (formation, cahier des charges, scores avant/après) n'apparaît pas dans le code.
- `node_modules/` est versionné sans `package.json` à la racine. Le fichier de verrouillage interne y mentionne `cwebp-bin` 7.0.1 (encodeur WebP), ce qui suggère qu'il a servi à convertir les images, mais aucun script ne le prouve.
- La galerie de la page d'accueil pointe encore vers les anciens fichiers (`data-lightbox="img/1.jpg"`, `img/3.bmp`…), absents de ce dépôt : l'agrandissement des images est à vérifier.
- Sur `contact.html`, le lien du logo pointe vers `agenceweb.html`, qui n'existe pas.
- Envoi du formulaire : `formHandler.js` ne prend en charge que les formulaires sans attribut `action`, or celui de `contact.html` en a un ; de plus `form_1.php` attend un champ `input_504` dont l'identifiant a été renommé dans la page. L'envoi est donc à vérifier.
- `style.css` référence `img/pageload-spinner.gif`, absent du dépôt.
- La balise `<meta name="keywords">` de la page d'accueil contient toujours une liste répétitive de mots-clés.
- La page d'accueil charge jQuery 3.5.1 depuis un CDN alors que la page de contact charge la copie locale (2.1.0).
- L'identifiant de mesure Google Analytics présent dans les pages est à vérifier avant toute mise en ligne.
