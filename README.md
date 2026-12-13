# TWEENS

**La bibliothèque de templates motion & UI** — 276 templates avec aperçus réels, fiches
détaillées et démos exécutables, entièrement statique et auto-hébergé.

Site en production : **https://tweens-io.vercel.app**

<a href="README.en.md"><img src="https://img.shields.io/badge/%F0%9F%87%AC%F0%9F%87%A7_Read_in_English-17140F?style=for-the-badge" alt="Read this README in English" height="34"></a>

Fichiers de traduction : `i18n.py`, `glossary.json`, `translation-memory.json` (racine du dépôt).

| | |
|---|---|
| Templates publiés | 276 (126 gratuits, 150 premium de démonstration) |
| Catégories éditoriales | 9 — menus, survol, typographie, galeries, transitions, 3D, scroll, interface, mise en page |
| Collections curatées | 8 |
| Projets sources embarqués | 352 démos exécutables sous `/repos/<Projet>/` |
| Étoiles cumulées des dépôts d'origine | 71 389 |
| URLs dans le sitemap | 280 |
| Poids d'une page | ≈ 40 Ko gzip, hors vignettes |
| Dépendances à l'exécution | aucune, hors `/vendor` auto-hébergé |

## Sommaire

- [Ce que fait le site](#ce-que-fait-le-site)
- [URLs publiques](#urls-publiques)
- [Structure du dépôt](#structure-du-dépôt)
- [Démarrage local](#démarrage-local)
- [Scripts](#scripts)
- [Comment le catalogue est fabriqué](#comment-le-catalogue-est-fabriqué)
- [Format des données](#format-des-données)
- [Traduction automatique français ↔ anglais](#traduction-automatique-français--anglais)
- [Animation : couche motion](#animation--couche-motion)
- [Hero cinématique](#hero-cinématique)
- [Choix techniques](#choix-techniques)
- [Accessibilité](#accessibilité)
- [Référencement et performance](#référencement-et-performance)
- [Déploiement](#déploiement)
- [Contrôles qualité](#contrôles-qualité)
- [Licences et crédits](#licences-et-crédits)

## Ce que fait le site

TWEENS est un catalogue de templates d'animation et d'interface. Chaque entrée est un
projet open source réel, importé avec son historique Git, photographié automatiquement,
puis publié sur une fiche dédiée qui pointe vers une démo exécutable.

Le site est **statique pur** : des fichiers HTML générés par un script Python, aucune base
de données, aucun serveur applicatif, aucun appel réseau tiers à l'exécution. Il fonctionne
sur n'importe quel hébergeur de fichiers, y compris ouvert depuis le disque.

Fonctionnalités principales :

- **Bibliothèque** : recherche plein texte, filtres par catégorie, par prix et par langage,
  cinq tris, deep-links partageables (`?q=`, `?cat=`, `?price=`, `?lang=`, `?sort=`), compteur
  de résultats et panier de démonstration conservé en `localStorage`.
- **Fiches template** : aperçu plein cadre, description complète, métadonnées (langage,
  nombre de fichiers, licence, date de mise à jour), lien démo et lien code source.
- **Collections** : huit sélections éditoriales qui regroupent les templates par usage.
- **Bascule FR / EN** immédiate, sans rechargement, mémorisée d'une visite à l'autre.
- **PWA installable** : manifeste, icônes, couleur de thème, page 404 avec suggestions.
- **Robuste sans JavaScript** : tout le contenu reste lisible, aucune animation n'est
  nécessaire à la compréhension.

## URLs publiques

| Route | Contenu |
|---|---|
| `/` | accueil : hero cinématique, collections, sélection, méthode, FAQ |
| `/library/` | bibliothèque complète, filtres et tri |
| `/collections/` | les huit collections éditoriales |
| `/about/` | méthode, licences, FAQ, confidentialité |
| `/templates/tween-<slug>.html` | une fiche par template, indexée et canonique |
| `/repos/<Projet>/` | la démo d'origine, exécutable telle quelle |
| `/404.html` | page d'erreur avec suggestions |

Deux règles d'URL sont structurelles et ne doivent pas être modifiées :

- les dossiers de démonstration gardent leur **barre oblique finale** (`/repos/<Projet>/`),
  car les démos utilisent des chemins relatifs ;
- aucune redirection `/demo/*` vers un autre domaine, et aucune route `/tween-:slug` :
  cela casserait les liens déjà partagés.

## Structure du dépôt

```text
.
├── index.html              accueil (hero dot-matrix, collections, méthode, FAQ)
├── library.html            bibliothèque : 276 templates, filtres, tri, deep-links
├── collections.html        8 collections éditoriales
├── about.html              méthode, licences, FAQ, confidentialité
├── 404.html                page 404 avec suggestions
├── templates/              276 fiches individuelles (canonical + JSON-LD Product)
├── img/                    276 vignettes WebP capturées depuis les démos
├── repos/                  352 projets sources, arborescences intactes
├── fonts/                  police monospace auto-hébergée du rendu en points
├── vendor/                 GSAP 3.15.1 + Lenis 1.3.30, auto-hébergés
├── scripts/                chaîne de fabrication (Python 3)
│   ├── build_tweens.py     génère les pages, les fiches et le sitemap
│   ├── capture_thumbs.py   capture les vignettes avec un navigateur sans interface
│   ├── dot_hero.py         calcule les figures en points du hero (hero_dots.json)
│   ├── dot_matrix.py       rastérisation de texte en matrice de points
│   ├── repoforge.py        importe les dépôts GitHub dans repos/
├── i18n.py                 traduction FR ↔ EN hors ligne (mémoire + glossaire)
├── glossary.json           vocabulaire FR → EN (1 400 mots, 47 expressions)
├── translation-memory.json segments FR ↔ EN validés
├── README.md               ce document, source française
├── README.en.md            version anglaise générée, ne pas éditer à la main
├── manifest.webmanifest    PWA installable
├── og.jpg                  image de partage social
├── sitemap.xml             280 URLs
├── robots.txt              indexation complète
├── vercel.json             en-têtes de sécurité, cache, redirections
└── .nojekyll               neutralise Jekyll si le dépôt est servi par GitHub Pages
```

Les fichiers de `scripts/` commençant par un souligné (`_base.css`, `_app.js`,
`_library_template.html`, …) sont les sources du site : ce sont des gabarits lus par
`build_tweens.py`. Les pages à la racine sont des **produits** de la génération ; toute
modification manuelle y est écrasée au build suivant.

## Démarrage local

Prérequis : Python 3.10 ou plus récent. `Pillow` est nécessaire pour recapturer les
vignettes, pas pour servir le site.

```bash
git clone https://github.com/kakporosaire953-creator/Tweens.git
cd Tweens

python3 -m http.server 8080        # http://localhost:8080
```

Le site doit être servi par un serveur HTTP, pas ouvert en `file://` : les chemins absolus
(`/img/…`, `/vendor/…`) et les démos en dépendent.

Pour régénérer le site après une modification de `scripts/` :

```bash
python3 -m pip install pillow
python3 scripts/build_tweens.py    # écrit index.html, library.html, templates/, sitemap.xml
```

## Scripts

| Commande | Effet |
|---|---|
| `python3 scripts/build_tweens.py` | régénère toutes les pages et le sitemap depuis `scripts/` |
| `python3 scripts/capture_thumbs.py` | recapture les vignettes WebP des démos |
| `python3 scripts/dot_hero.py` | recalcule les figures en points du hero |
| `python3 scripts/repoforge.py inventory <url>` | inventorie un compte GitHub sans rien cloner |
| `python3 scripts/repoforge.py all <url>` | inventorie, clone et fusionne les dépôts dans `repos/` |
| `python3 i18n.py readme` | régénère la version anglaise du README |
| `python3 i18n.py learn` | reconstruit la mémoire de traduction depuis deux fichiers alignés |
| `python3 i18n.py report` | liste les segments non traduits et les mots hors glossaire |
| `python3 i18n.py check` | échoue si la traduction est incomplète ou périmée |
| `npm run dev` | alias de `python3 -m http.server 8080` |
| `npm run build` | alias de `python3 scripts/build_tweens.py` |
| `npm run i18n:readme` | alias de `python3 i18n.py readme` |
| `npm run i18n:check` | alias de `python3 i18n.py check` |

## Comment le catalogue est fabriqué

La chaîne est linéaire, reproductible et sans service externe :

1. **Import** — `repoforge.py` inventorie les dépôts publics d'un compte GitHub, les clone
   avec leur historique, les fusionne dans `repos/` sans renommer un seul fichier, puis
   écrit un manifeste de métadonnées.
2. **Sélection** — chaque projet retenu reçoit une catégorie, une licence et une date de
   mise à jour ; les descriptions sont nettoyées (espaces compactés) et conservées **en
   entier**, sans troncature.
3. **Capture** — `capture_thumbs.py` ouvre chaque démo dans un navigateur sans interface,
   attend la fin des animations et enregistre une vignette WebP dans `img/`.
4. **Rendu en points** — `dot_hero.py` transforme les textes du hero en coordonnées de
   points et écrit ``hero_dots.json`, embarqué dans la page d'accueil.
5. **Génération** — `build_tweens.py` assemble les gabarits de `scripts/`, injecte les
   données du catalogue, calcule les compteurs, écrit une fiche par template et produit le
   sitemap.
6. **Traduction** — `i18n.py` produit la version anglaise du README et vérifie que la
   bascule FR/EN du site ne laisse aucun libellé manquant.

Aucune de ces étapes n'est indispensable au fonctionnement du site une fois généré : le
dépôt peut être servi tel quel.

## Format des données

Le catalogue est injecté dans les pages sous forme d'un tableau JavaScript. Chaque entrée
contient les champs suivants :

| Champ | Type | Rôle |
|---|---|---|
| `slug` | texte | identifiant du template, sert d'URL de fiche |
| `title` | texte | nom affiché |
| `desc` | texte | description complète, jamais tronquée |
| `cat` | texte | catégorie parmi les neuf |
| `lang` | texte | langage principal détecté |
| `price` | nombre | 0 pour un template gratuit |
| `stars` | nombre | étoiles du dépôt d'origine |
| `date` | texte | date de dernière mise à jour |
| `files` | nombre | nombre de fichiers publiés |
| `license` | texte | licence d'origine, vide si absente |
| `url` | texte | dépôt source |
| `path` | texte | chemin de la démo locale |

Les vignettes sont calculées à l'affichage à partir du `slug` ; un chemin d'image relatif
en dur casserait les pages situées dans `templates/`.

## Traduction automatique français ↔ anglais

Le site est écrit en français et propose une bascule FR / EN instantanée. Cette bascule
s'appuie sur un dictionnaire embarqué dans la page, sans requête réseau : le visiteur n'a
jamais à attendre une traduction.

La documentation suit la même logique, entièrement **hors ligne** : un script lit la source
française, la découpe en segments, les traduit avec une mémoire de traduction et un
glossaire locaux, puis écrit la version anglaise. Aucune clé d'API, aucun quota, aucun coût,
aucune donnée envoyée à un tiers, et une sortie identique d'une machine à l'autre.

### Fonctionnement

- `README.md` est la **seule source**. Il est écrit en français et versionné tel quel.
- `translation-memory.json` associe chaque segment français à son segment anglais
  validé : titres, paragraphes, puces, cellules de tableau. C'est la mémoire de traduction,
  au format des outils de traduction assistée.
- `glossary.json` contient le vocabulaire français vers anglais, du plus long au
  plus court : expressions d'abord, mots isolés ensuite. Il sert à proposer un brouillon
  pour tout segment encore absent de la mémoire.
- `i18n.py readme` écrit `README.en.md` en recollant les segments traduits. Le
  fichier généré porte un en-tête qui rappelle qu'il ne doit pas être modifié à la main.
- `i18n.py learn` reconstruit la mémoire à partir d'une paire de fichiers alignés.
- `i18n.py report` liste les segments non traduits et les mots hors glossaire.
- `i18n.py check` échoue si `README.en.md` est périmé, si un segment manque ou si un
  mot du glossaire reste inconnu.

Ce qui est protégé pendant la traduction : les blocs de code, le code en ligne, les URL,
les chemins de fichiers, les noms de commandes, les nombres, les balises HTML et les
identifiants d'ancre. La typographie française est convertie au passage : guillemets
français vers guillemets anglais, espace insécable avant deux-points supprimée.

### Boucle de travail

```bash
# après avoir modifié README.md
python3 i18n.py report     # segments manquants + mots hors glossaire
python3 i18n.py readme     # régénère README.en.md
python3 i18n.py check      # ce que lancera l'intégration continue
```

La même paire de commandes peut être branchée en intégration continue : une traduction
oubliée fait alors échouer la vérification avant la fusion.

Un segment nouveau apparaît dans `report`, avec un brouillon produit par le glossaire. On
valide ou corrige ce brouillon dans `translation-memory.json`, puis on relance la
génération : le segment est ensuite traduit automatiquement, à l'identique, pour toutes les
versions suivantes.

### Limites assumées

Une mémoire de traduction ne traduit pas à la place d'un traducteur : elle garantit la
cohérence, la rapidité et la reproductibilité. Le glossaire couvre le vocabulaire technique
récurrent ; les tournures idiomatiques sont traitées segment par segment. C'est le
compromis explicite du « sans service externe » : aucune phrase ne part sur le réseau, et
aucune ne s'améliore sans qu'on l'ait validée une fois.

## Animation : couche motion

Le site embarque **GSAP 3.15.1** (cœur, ScrollTrigger, SplitText, Flip, CustomEase) et
**Lenis 1.3.30**, auto-hébergés dans `vendor/` — aucun CDN, aucune requête tierce :

- défilement lissé Lenis piloté par le ticker GSAP, un seul `requestAnimationFrame` ;
- titre du hero révélé ligne par ligne, parallaxe du wordmark ;
- révélations au défilement : apparitions, cartes en cascade, compteurs animés ;
- section « méthode » épinglée, avec empilement scrubbé des trois étapes ;
- barre de progression de lecture, anneau de curseur contextuel, aimantation des boutons ;
- transition carte vers fiche, où l'aperçu s'agrandit plein cadre.

Toute la couche est facultative : en `prefers-reduced-motion`, les animations sont
neutralisées et l'état final est affiché directement ; sans JavaScript, tout reste visible.

## Hero cinématique

La page d'accueil reprend la séquence de mise en route de `superlocaldesign.com`, avec le
nom et les captures de TWEENS :

1. au chargement, les points apparaissent au centre puis convergent en formant deux
   bandeaux de points (`TWEENS 2026` à gauche, `276 TEMPLATES` à droite) et la marque ;
2. la composition pulse une fois, puis se dissout ;
3. au défilement, la section est épinglée sur environ cinq écrans : le manifeste s'écrit en
   points, les captures de templates s'envolent en bulles, un orbe dégradé pulse, puis une
   capture occupe tout le cadre et le hero se retire.

Rendu sur un `<canvas>` 2D, environ 3 500 points, sans WebGL : `scripts/_hero_scene.js`
pour l'animation, `scripts/hero_dots.json` pour les figures, générées par
`scripts/dot_hero.py`. Un seul ScrollTrigger en mode `scrub` pilote la séquence entière,
qui reste donc entièrement rembobinable. La police monospace du rendu est auto-hébergée
dans `fonts/`.

## Choix techniques

- **Statique pur.** Aucun framework, aucune base de données, aucun rendu côté serveur : les
  pages sont des fichiers. Le déploiement se résume à copier le dépôt.
- **Chemins absolus.** Toutes les références internes partent de la racine (`/img/…`,
  `/templates/…`) pour rester valides quel que soit le niveau de profondeur.
- **Barre oblique finale.** `trailingSlash` est activé : les démos utilisent des chemins
  relatifs et se casseraient sans lui.
- **Dépendances auto-hébergées.** GSAP et Lenis sont versionnés dans `vendor/`, jamais
  chargés depuis un CDN : pas de panne tierce, pas de fuite de référent, pas de blocage
  par un filtre de réseau.
- **Vignettes compressées.** Chaque capture est réduite et convertie en WebP à la
  génération, ce qui explique le poids contenu des pages de bibliothèque.
- **Descriptions complètes.** Les descriptions ne sont ni tronquées à la génération, ni
  coupées en CSS : une carte affiche toujours le texte entier de son template.
- **Thème unique, assumé.** Une palette papier, encre, orange et lilas, déclinée en
  variables CSS, sans mode sombre séparé.

## Accessibilité

- landmarks HTML (`header`, `main`, `footer`, `nav`), un seul titre de niveau un par page ;
- lien d'évitement vers le contenu principal ;
- focusvisible sur tous les éléments interactifs, y compris les menus personnalisés ;
- contrastes vérifiés sur les textes courants et les pastilles ;
- `prefers-reduced-motion` respecté : aucune information portée par une animation seule ;
- libellés explicites sur les filtres, les tris et le panier ;
- navigation clavier complète, y compris pour la bascule de langue et l'ouverture du menu
  mobile.

## Référencement et performance

- une URL stable et canonique par template, 280 URLs déclarées dans `sitemap.xml` ;
- données structurées `Product` sur chaque fiche, `WebSite` et `SearchAction` sur
  l'accueil ;
- balises de partage social (`og:`, `twitter:`) et image dédiée ;
- images en WebP, dimensions déclarées, chargement différé hors du premier écran ;
- aucune requête tierce : le premier rendu ne dépend d'aucun domaine externe ;
- cibles mesurées sur la version en production : premier rendu immédiat, animation du hero
  à 53 images par seconde sur un portable de milieu de gamme.

## Déploiement

Le site est servi par Vercel depuis la branche `main`.

```bash
git push origin main    # déclenche le déploiement
```

`vercel.json` porte les règles qui comptent :

- `trailingSlash` et `cleanUrls` activés, pour que `/library/` et `/library.html` se
  répondent sans redirection cassée ;
- en-têtes de sécurité : type de contenu figé, anti-cadrage, politique de référent,
  permissions désactivées, HSTS ;
- cache long et immuable sur `/img/`, `/vendor/` et les icônes, cache d'une semaine sur
  `/repos/` ;
- une seule redirection tolérée, de `/demo/*` vers `/repos/*`.

Le fichier `.nojekyll` neutralise Jekyll si le dépôt est un jour servi par GitHub Pages.

Aucune variable d'environnement n'est nécessaire : le build local et la génération de la
traduction fonctionnent avec la seule bibliothèque standard, `Pillow` restant la seule
dépendance optionnelle.

## Contrôles qualité

Chaque livraison est vérifiée sur le site en production, en ordinateur et en téléphone :

- aucune erreur de console, aucun statut d'erreur sur les six routes principales ;
- un seul titre de niveau un par page ;
- aucun débordement horizontal, y compris en 360 points de large ;
- aucune description tronquée dans la bibliothèque : chaque texte est comparé à sa hauteur
  réelle d'affichage ;
- parcours complets : recherche, filtres, tri, panier, bascule FR / EN, lien démo ;
- rendu vérifié sans JavaScript et en mouvement réduit.

## Licences et crédits

Chaque projet de `repos/` conserve sa licence d'origine, reproduite sur sa fiche. Les
vignettes sont des captures des démos correspondantes et restent la propriété de leurs
auteurs. Les templates sont crédités par leur titre et par le lien vers leur dépôt source.

Le code propre au site — pages générées, feuilles de style, scripts d'animation, outillage
Python — est publié dans ce dépôt sans restriction d'usage commercial, à l'exception des
dépendances de `vendor/` qui gardent leurs licences respectives.

## Questions fréquentes

**Le site a-t-il besoin d'un serveur ou d'une base de données ?**
Non. Ce sont des fichiers HTML, CSS, JavaScript et WebP.

**Comment ajouter un template ?**
Importer le dépôt dans `repos/`, capturer sa vignette, ajouter son entrée au catalogue,
puis relancer `python3 scripts/build_tweens.py`.

**Pourquoi les prix sont-ils affichés alors que rien n'est vendu ?**
Le catalogue est une démonstration : le panier et les prix sont fonctionnels, mais aucun
paiement n'est traité et aucune donnée bancaire n'est demandée.

**Comment corriger une traduction anglaise ?**
Modifier le segment concerné dans `translation-memory.json`, puis relancer la
génération ; `README.en.md` ne se modifie jamais directement.

**Le site fonctionne-t-il hors ligne ?**
Les pages et le catalogue oui, les démos dépendant de fichiers locaux également. Seul le
manifeste fait de lui-même une installation en application.
