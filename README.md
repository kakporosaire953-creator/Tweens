# Tweens

**La bibliothèque de templates motion & UI** — 276 templates, aperçus réels,
code source et démos en ligne.

- Site : déployé sur Vercel depuis la racine de ce dépôt
- Démos : `repos/<Projet>/` (servies par GitHub Pages)
- Fiches template : `templates/tween-<slug>.html`

## Structure

```
index.html              accueil
library.html            bibliothèque (filtres, tri)
collections.html        collections éditoriales
about.html              méthode, licences, FAQ
templates/              276 fiches individuelles
img/                    276 vignettes WebP
repos/                  352 projets sources (démos)
vercel.json             configuration de déploiement
.nojekyll               désactive Jekyll sur GitHub Pages
```

## Régénérer

```bash
python3 scripts/build_tweens.py      # pages + fiches + sitemap
python3 scripts/capture_thumbs.py    # recapturer les vignettes
```

## Licences

Chaque projet de `repos/` conserve sa licence d'origine.
