# Even Cargo Website

This is a two-page static website built for the Even Cargo Software Developer Intern assignment. It uses plain HTML and CSS, with no frameworks or build tools.

## Pages

- **`index.html`** is the homepage. It covers Even Cargo’s work, journey, philosophy, services, partners, and closing message.
- **`impact.html`** presents the impact figures, mobility and workplace findings, employment model, Mahila Rozgar Maah, inclusion projects, and women's stories.

Both pages share `styles.css`, which controls the colors, typography, layout, responsive behavior, buttons, and fixed navigation.

## Images and placeholders

The supplied Even Cargo logo appears in the navigation, and the supplied India map appears on the impact page. Photo and partner logo areas remain placeholders where assets were not available. Women's story photos, narratives, and quotes are also placeholders so no details are invented.

To add a photo, place an `<img src="..." alt="...">` inside the existing photo placeholder. The placeholder keeps its shape, and the image fills it using `object-fit: cover`.

## Viewing the site

Open `index.html` in a browser and use the navigation to move between pages. There is no setup or build step.
