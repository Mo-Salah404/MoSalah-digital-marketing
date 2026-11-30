# Mo Salah | Digital Marketing Website

A responsive landing page for a digital marketing agency, built with HTML, Tailwind CSS and a small custom stylesheet. No JavaScript is used.

## Sections

1. Navbar
2. Hero (headline, features, buttons, animated growth dashboard)
3. Services
4. Stats
5. Team
6. Contact and footer

## Project structure

```
mo-salah-marketing/
├── index.html          # page structure and content
├── css/
│   └── main.css        # custom styles (font, bar animation)
├── assets/
│   └── images/         # put your logo and photos here
├── .gitignore
└── README.md
```

## Run locally

No build step is needed. Open `index.html` in your browser (an internet connection is required to load Tailwind, Font Awesome and the font).

## Customize

- Brand name, phone, email and address: edit `index.html`.
- Team photos: add images to `assets/images/` and replace the `fa-user-circle` icon blocks with `<img>` tags.
- Colors: the theme uses Tailwind's `orange`, `pink` and `violet` classes. Replace them with any other Tailwind color.

## Publish with GitHub Pages

1. Push this folder to a GitHub repository.
2. Go to **Settings > Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
4. Your site will be live at `https://<your-username>.github.io/<repository-name>/` after a minute or two.

## Notes

- Tailwind is loaded from its CDN, which is fine for a demo or portfolio. For a production site, build Tailwind with its CLI to ship a smaller CSS file.
- The contact form has no backend yet. Connect it to a service such as Formspree or Netlify Forms.
- Names, numbers and statistics are placeholders.
