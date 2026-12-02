# sportpsy-redesign

Clean, responsive rebuild of [sport-psychologie.org](https://www.sport-psychologie.org/) as a dependency-free static website (semantic HTML5 + modern CSS + a few lines of vanilla JS), matching the original design, navigation, and content.

## Structure

```
index.html        Home (Sports / music / news columns)
angebot.html      Services (anchors: #angebot, #teamcoaching, #sport, #musiker)
ueber-mich.html   About (#uebermich)
referenzen.html   References
partner.html      Partners (#partner)
kontakt.html      Contact (#contact_2)
impressum.html    Legal notice (#impressum)
downloads.html    Downloads (#downloads)
assets/css/style.css
assets/js/main.js
```

## Images

The design reuses the original site's public image assets (header banner, logo, photos,
icons) via direct URLs so the redesign renders identically. To make the repo
self-contained, download those images into `assets/img/` and replace the URLs.

## Responsive behavior

- Desktop: image banner header with logo and top navigation (Angebot has a
  Musik/Sport submenu), three-column home layout.
- Tablet (<= 900px): columns stack vertically.
- Mobile (<= 640px): navigation collapses into a menu toggle.

## Run locally / deploy

Any static file server works:

```
python3 -m http.server 8000
```

The repo is published via GitHub Pages (branch `main`, root) at
https://firstagent-git.github.io/sportpsy-redesign/
