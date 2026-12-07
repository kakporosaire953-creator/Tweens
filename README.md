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
