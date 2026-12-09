# Project context

This is a personal website for people who may know Sándor mainly through work. Keep changes consistent with a curated, occasionally updated introduction to his wider interests and experiences.

# Frontend guidance

- The site is hosted as static pages on GitHub Pages. Keep it deployable without a server-side runtime.
- Pages are written in HTML and share styling through `styles.css`. Follow the existing semantic markup, navigation, CSS naming, and responsive patterns.
- Prefer shared styles in `styles.css` and reuse its CSS custom properties instead of adding one-off styling.
- There is currently no JavaScript or frontend build tooling. For features that need interaction, prefer small, dependency-free browser JavaScript and keep the rest of the site usable without it.
- Avoid adding a framework, package manager, or build step unless the user asks for one.
- Use the local preview instructions in `README.md` to check affected pages and their responsive layout.