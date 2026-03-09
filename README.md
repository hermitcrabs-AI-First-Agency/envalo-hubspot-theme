# Envalo HubSpot Theme

Starter HubSpot CMS theme scaffold for rebuilding the Envalo Figma design with reusable modules.

## Structure

- `theme.json` - theme metadata and global style controls
- `templates/` - page and blog templates
- `partials/` - shared header and footer
- `modules/` - reusable content modules
- `css/` - global styles
- `js/` - theme scripts

## Next Build Steps

1. Connect Figma style tokens (colors, typography, spacing) into `theme.json` and `css/main.css`.
2. Build section modules for each Figma block (hero, features, testimonials, pricing, CTA, footer).
3. Assemble `templates/home.html` with drag-and-drop section defaults.
4. Validate and upload with HubSpot CLI.
