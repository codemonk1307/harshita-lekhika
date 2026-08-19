# Harshita Mishra — Portfolio

A single-file portfolio site for an author, educator and literary community builder.
No build step, no dependencies, no framework. Open `index.html` and it runs.

## Files

```
index.html            # the entire site — markup, styles, scripts
harshita-mishra.jpg   # profile photo (hero portrait + contact signature)
README.md
```

## Running it

Open `index.html` in any modern browser. That is the whole setup.

To deploy, upload both `index.html` and `harshita-mishra.jpg` to any static host
(GitHub Pages, Netlify, Vercel, or plain shared hosting). Keep them in the same
folder — the image is referenced by a relative path.

## How it is built

- **Design tokens.** Every colour, radius, font, spacing and timing value is a CSS
  custom property on `:root`. Component styles never hardcode a value.
- **Dual theme.** Light (warm ivory) is the default; dark is opt-in. The choice
  persists in `localStorage` and is applied by an inline script in `<head>` before
  first paint, so there is no flash of the wrong palette. `<meta name="theme-color">`
  tracks the active theme.
- **Mobile-first responsive.** Base styles target small screens; `min-width` media
  queries add complexity upward. `clamp()` handles fluid type and spacing so few
  breakpoints are needed. Verified with no horizontal scroll from 320px to 1920px.
- **No dependencies.** Vanilla JS, no jQuery. Icons are an inline SVG sprite, so
  there are zero icon requests. Google Fonts is the only external resource.
- **Observer-driven.** `IntersectionObserver` powers scroll reveals, the scroll-spy
  nav, the count-up statistics, the sticky-header state and the back-to-top button.
  There are no layout-thrashing scroll handlers.
- **Accessibility.** Skip link, visible focus rings, `aria-current` on the active nav
  item, `aria-expanded` on the menu and timeline, labelled icon buttons, and a full
  `prefers-reduced-motion` path that disables animation.

## Sections

Hero · About · Experience (expandable timeline) · Impact · Works · Teaching ·
Voices (carousel) · Communities · Contact · Reading list · Footer

## Forms

The site is fully static, so there is no server to post to. The contact form and the
reading-list form validate input and then open the visitor's email client with the
message pre-filled, addressed to `harshitam966@gmail.com`.

To switch to a real backend later, replace the `mailto:` handoff in the contact and
newsletter handlers near the bottom of `index.html` with a `fetch()` to an endpoint
such as Formspree, Netlify Forms or Web3Forms.

## Customising

- **Colours** — edit the `--accent`, `--bg` and text tokens in `:root` and
  `[data-theme="dark"]`. Everything else follows automatically.
- **Photo** — replace `harshita-mishra.jpg`. If the crop sits oddly, adjust
  `object-position` on `.portrait__frame img`.
- **Rotating hero roles** — edit the `list` array in the role rotator script.
- **Content** — all copy lives in the markup; there are no content arrays to sync.
