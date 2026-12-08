# TWEENS

**La bibliothèque de templates motion & UI** — 276 templates avec aperçus réels,
fiches détaillées et démos exécutables.

- Production : https://tweens-io.vercel.app
- Démos : `/repos/<Projet>/` (servies par le même déploiement)
- Fiches : `/templates/tween-<slug>.html` (une URL par template, indexée)

## Structure

```
index.html              accueil (hero dot-matrix, collections, méthode, FAQ)
library.html            bibliothèque : 276 templates, filtres, tri, deep-links
collections.html        8 collections éditoriales
about.html              méthode, licences, FAQ, confidentialité
404.html                page 404 avec suggestions
templates/              276 fiches individuelles (JSON-LD + canonical)
img/                    276 vignettes WebP capturées depuis les démos
repos/                  352 projets sources (démos exécutables)
favicon.*  icon-*.png   identité visuelle
manifest.webmanifest    PWA installable
og.jpg  sitemap.xml  robots.txt  vercel.json  .nojekyll
```

## Développement

```bash
python3 -m http.server 8080          # servir le site localement
python3 scripts/build_tweens.py      # régénérer pages, fiches, sitemap
python3 scripts/capture_thumbs.py    # recapturer les vignettes
```

## Choix techniques

- **Statique pur** : aucun framework, aucun build côté serveur, 40 Ko gzip par page.
- **Chemins absolus** (`/img/…`, `/templates/…`) : insensibles au `trailingSlash`.
- **Démos préservées** : `trailingSlash: true` est indispensable, les démos utilisant
  des chemins relatifs (`js/…`, `css/…`).
- **Accessibilité** : landmarks, skip-link, `prefers-reduced-motion`, focus visible.
- **SEO** : une URL par template, canonical, JSON-LD `Product`, sitemap 280 URLs.

## Licences

Chaque projet de `repos/` conserve sa licence d'origine, affichée sur sa fiche.

## Animation (couche motion)

Le site embarque **GSAP 3.15** (core, ScrollTrigger, SplitText, Flip, CustomEase) et **Lenis 1.3**,
auto-hébergés dans `/vendor` — aucun CDN, aucune requête tierce :

- défilement lissé Lenis piloté par le ticker GSAP (un seul `requestAnimationFrame`) ;
- titre du hero révélé ligne par ligne (SplitText), parallaxe du wordmark ;
- révélations au scroll (`.rv`, cartes en cascade, tuiles des bandeaux, compteurs animés) ;
- section « méthode » épinglée (ScrollTrigger `pin` + empilement scrubbé des trois étapes) ;
- barre de progression de lecture, anneau de curseur contextuel, aimantation des CTA ;
- transition carte → fiche (l'aperçu s'agrandit plein cadre).

Accessibilité : `prefers-reduced-motion` désactive toute la couche et affiche l'état final
(aucun contenu n'est conditionné à une animation) ; sans JavaScript, tout reste visible.

## Hero cinématique

La page d'accueil reprend la séquence de *superlocaldesign.com* :

1. au chargement, les points convergent vers le centre puis dessinent deux bandeaux en
   matrice de points (*TWEENS 2026* / *276 TEMPLATES*) et la marque `tweens` ;
2. la composition pulse une fois puis se dissout ;
3. au défilement (section épinglée ≈ 5 écrans, un seul ScrollTrigger `scrub` donc
   entièrement rembobinable) : le manifeste s'écrit en points, les captures de templates
   s'envolent en bulles, un orbe dégradé pulse, puis une capture passe plein cadre.

Tout est rendu sur un `<canvas>` 2D (≈ 3 500 points), sans WebGL ni librairie 3D :
`scripts/_hero_scene.js` + figures générées par `scripts/dot_hero.py` (`hero_dots.json`).
La police monospace du rendu est auto-hébergée (`/fonts/mono-bold.woff2`).
