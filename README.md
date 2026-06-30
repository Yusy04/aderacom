# ADERACOM — Instalații de gaze naturale

Site static pentru ADERACOM SRL (servicii instalații gaze naturale — autorizați ISCIR & ANRE).

## Live

GitHub Pages: https://yusy04.github.io/aderacom/

## Structură

Site-ul este complet static, randat în client. Paginile sunt fragmente `*.dc.html`
procesate de un mic runtime (`support.js`) care încarcă React/ReactDOM/Babel de pe CDN
și asamblează componentele partajate (`Header`, `Footer`) prin `<dc-import>`.

| Fișier                     | Pagina            |
| -------------------------- | ----------------- |
| `index.html`               | Redirect → Acasă  |
| `Acasa.dc.html`            | Acasă             |
| `Despre-noi.dc.html`       | Despre noi        |
| `Servicii.dc.html`         | Servicii          |
| `Contact.dc.html`          | Contact           |
| `Confidentialitate.dc.html`| Politică de confidențialitate |
| `Header.dc.html`           | Antet partajat    |
| `Footer.dc.html`           | Subsol partajat   |
| `support.js`               | Runtime de randare |
| `image-slot.js`            | Helper pentru imagini |
| `images/`, `uploads/`      | Resurse media     |

## Rulare locală

Fiind static, are nevoie doar de un server HTTP (fetch-ul fragmentelor nu merge prin `file://`):

```bash
python3 -m http.server 8000
# apoi deschide http://localhost:8000/
```

## Deploy

Hostat pe GitHub Pages din branch-ul `main` (rădăcină). Fișierul `.nojekyll`
dezactivează procesarea Jekyll, astfel încât toate fișierele sunt servite ca atare.
