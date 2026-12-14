# Saint Clair Studios

> Portfolio website of artist **Alexander Saint Clair Slatte**.

## Features

- Gallery pages for the **Lost in** and **Bodies** series
- About page with biography and self portrait
- Shop page in a *coming soon* state
- Commission page, enquiries by email only
- Responsive image grid for desktop, tablet and mobile

## Tech stack

- HTML5 static pages
- Inline CSS3 with a responsive grid
- Helvetica, black and white, accent `#5c0c0c`
- `mailto:` contact
- Hosted on GitHub

## Structure

```
.
├── index.html        # home
├── lost-in.html      # "Lost in" series
├── bodies.html       # "Bodies" series
├── about.html        # biography
├── shop.html         # coming soon
├── commission.html   # commissions
└── src/              # artwork images
```

## Run locally

```bash
git clone https://github.com/GSS-99/SaintClairStudios.git
cd SaintClairStudios
python3 -m http.server 8000
```

Then open http://localhost:8000, or just open `index.html` in your browser.

## Notes

- Styles live in a `style` block on each page. Change one, change them all.
- New artwork goes in `src/`, then into the grid on its series page.

## License

© Alexander Saint Clair Slatte. All artwork and images are all rights reserved.