# Hoora (Kimi) Rezaei Moghaddam

Personal portfolio website built on the official [Astroplate](https://github.com/zeon-studio/astroplate) starter by Zeon Studio.

## Stack

- Astro
- Tailwind CSS
- TypeScript
- Astroplate's native dark/light theme switcher

The website defaults to dark mode and includes a visible switch to light mode. The page is a single-page professional profile. It does not include work-project case studies, template demo posts, or a profile photograph.

## Local development

Clone with the theme submodule:

```bash
git clone --recurse-submodules https://github.com/HRezaeiM/hrezaeim.github.io.git
cd astroplate
cp -a ../site-overrides/src/. src/
cp -a ../site-overrides/public/. public/
pnpm install --frozen-lockfile
pnpm run dev
```

## Deployment

GitHub Actions checks out the Astroplate submodule, overlays the personal site configuration and content, removes unused demo content, builds the Astro site, and deploys `dist/` to GitHub Pages.

## Theme and license

Astroplate is MIT licensed. Its original demonstration images are not redistributed or used on this portfolio. See the theme submodule and its license for details.
