# Jazz Log

Bitácora de mi estudio de guitarra jazz. Sitio Jekyll servido por GitHub Pages
en **https://mbergr.github.io/jazz-log/**. El blog es el sitio entero: la
portada es la lista de entradas.

## Crear una entrada

Crea `_posts/AAAA-MM-DD-titulo-con-guiones.md` con este front matter y escribe
en Markdown debajo del segundo `---`:

```yaml
---
layout: post
title: "Tu título"
date: AAAA-MM-DD
description: "Una línea para SEO y el excerpt del listado."
---
```

## Publicar

```bash
git add -A
git commit -m "Nueva entrada: título"
git push
```

GitHub Pages hace el deploy automáticamente; tarda **1–3 minutos** en reflejarse.

## Preview local (opcional)

Requiere Ruby + la gem `github-pages`:

```bash
bundle exec jekyll serve --baseurl "/jazz-log"
# http://localhost:4000/jazz-log/
```
