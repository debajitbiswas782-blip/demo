# Designing Dreams – Interior Designing & Home Solutions

Static website for Designing Dreams, Sakuntala Road, Dhaleswar, Agartala, Tripura 799001. No build step: plain HTML, CSS and JavaScript.

## Structure

```
index.html          page markup, SEO tags, LocalBusiness data
css/style.css       all styles (colour tokens at the top)
js/main.js          projects, services, enquiry form, menu, animations
assets/img/         project photographs
robots.txt, sitemap.xml
```

## Run locally

```
python3 -m http.server 8000
```
Open http://localhost:8000

## Deploy on GitHub Pages

1. Create a repository and push these files to the `main` branch.
2. Open Settings > Pages, choose "Deploy from a branch", branch `main`, folder `/ (root)`, and save.
3. After the site is live, put its address into `sitemap.xml` and `robots.txt`, and set absolute `og:image` and canonical URLs in `index.html`.

## Editing content

- **Business details:** phone, WhatsApp number and map links appear in `index.html` and at the top of `js/main.js` (`NUM`).
- **Projects:** edit the `PR` list in `js/main.js`. Each entry is category, image key, title, description, materials, inspiration, image position, and an optional concept flag.
- **Photos:** add files to `assets/img/` and register them in the `IMG` object in `js/main.js`.
- **Services:** edit the `SV` list in `js/main.js`; `SI` maps services to photos.

## Notes

- The enquiry form opens WhatsApp with the details prefilled. It does not store or email anything. To receive form submissions by email, connect a form service such as Formspree and update the submit handler.
- `executive-office-concept.jpg` is a concept image, not a completed project, and is labelled that way on the site.
