# sportpsy-redesign

Clean, responsive rebuild of [sport-psychologie.org](https://www.sport-psychologie.org/) as a dependency-free static website (semantic HTML5 + modern CSS + a few lines of vanilla JS).

## Structure

```
index.html        Home (Sports / Music / News)
angebot.html      Services
ueber-mich.html   About
referenzen.html   References
partner.html      Partners
kontakt.html      Contact
impressum.html    Legal notice
downloads.html    Downloads
assets/css/style.css
assets/js/main.js
assets/img/       Place image assets here (logo, partner logos)
```

## Responsive behavior

- Desktop: fixed navigation, three-column card layout on the home page.
- Tablet (<= 900px): cards stack vertically.
- Mobile (<= 640px): navigation collapses into a menu toggle, hero and content scale down.

## Run locally

Any static file server works, e.g.:

```
python3 -m http.server 8000
```

then open http://localhost:8000/.
