# bradley-global-custom-styles

Tailwind v4 build for Edlio pages.

## Theme strategy

- Use built-in Tailwind utilities for layout, spacing, typography, and components.
- Keep customization focused on school branding tokens only:
  - `bradley-blue`
  - `bradley-gold`

`input.css` imports full Tailwind and uses an inline safelist (`@source inline(...)`) because Edlio hosts page HTML remotely.
That keeps you on built-in Tailwind utilities without relying on local file scanning.

## Build

```bash
npm run build
```
