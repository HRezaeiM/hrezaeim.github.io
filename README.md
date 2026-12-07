# Hoora Rezaei Moghaddam | Applied AI Portfolio

This portfolio is built with [Hugoplate](https://github.com/zeon-studio/hugoplate), a Hugo and Tailwind CSS starter released under the MIT licence.

## Local development

Requirements: Hugo Extended 0.165.0+, Go 1.24+, and Node.js 22+.

```bash
git clone --branch portfolio-redesign --recurse-submodules https://github.com/HRezaeiM/hrezaeim.github.io.git
npm install
hugo mod get -u
npm run build
hugo server
```

## Deployment

GitHub Actions builds the Hugo site and deploys the generated `public/` directory to GitHub Pages.

## Content

- Homepage content: `content/english/_index.md`
- Navigation: `config/_default/menus.en.toml`
- Theme colours and fonts: `data/theme.json`
- Additional styles: `assets/css/custom.css`

The portfolio intentionally uses no personal profile photograph. The header uses a text wordmark.
