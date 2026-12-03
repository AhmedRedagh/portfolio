# Ahmed Elgharbawy, Senior Flutter Developer

My portfolio site: the apps I've shipped, what I built in each, and my CV.

**Live site: [ahmedredagh.github.io/portfolio](https://ahmedredagh.github.io/portfolio/)**

[![Portfolio preview](og-image.png)](https://ahmedredagh.github.io/portfolio/)

## What's on it

- 10 apps live on Google Play and the App Store: Sanad Rewards, Sanad Business, Pulse, The Kitchen, Rawafed, CRM GTS, Islami Hub, A Year in Review, I-News TV and League+
- What I built in each one: health integrations (Apple Health, Google Fit), offline-first POS, ZATCA e-invoicing, Arabic/English RTL
- My CV as a PDF: [resume.pdf](resume.pdf)

## How it's built

A static site with no build step: plain HTML, CSS and JavaScript, installable as a PWA through `manifest.json`, and deployed to GitHub Pages by a GitHub Actions workflow on every push to `main`.

```
index.html      the site
apps/           app screenshots and assets
icons/          PWA icons
manifest.json   PWA manifest
resume.pdf      downloadable CV
404.html        not-found page
```

To run it locally, serve the folder with any static server, for example `python3 -m http.server`, and open http://localhost:8000.

## Contact

- Email: devahmedelgharbawy@gmail.com
- LinkedIn: [linkedin.com/in/devreda](https://www.linkedin.com/in/devreda)
- GitHub: [@AhmedRedagh](https://github.com/AhmedRedagh)
