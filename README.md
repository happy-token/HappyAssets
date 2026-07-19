# HappyAssets

Static brand assets for Happy Token services.

The Happy Token mark is based on `~/workspace/document/icons/TokenUsage/icon.svg`.
The login background follows the current `~/workspace/HappyAPIWeb` visual system:
warm off-white surface, faint grid/noise, and the ASCII sphere motif from the
homepage hero.

## Structure

```text
public/
  auth/
    logo.svg
    favicon.svg
    login-bg.svg
    login-bg-mobile.svg
    login-bg-v2.svg
    login-bg-mobile-v2.svg
    login-bg-v4.svg
    login-bg-mobile-v4.svg
    snippets/
      form.css
      form-mobile.css
      side-panel.html
docs/
  casdoor-page-configuration.md
```

## Local preview

Open `public/index.html` directly in a browser, or serve the folder:

```bash
npx wrangler pages dev public
```

## Deploy

```bash
npm install
npm run deploy:prod
```

Production URLs:

```text
https://assets.happy-token.cn
https://happy-assets.pages.dev
```

`assets.happy-token.cn` is the preferred custom domain. `happy-assets.pages.dev`
remains available as the Cloudflare Pages fallback URL.

Casdoor configuration instructions:

```text
docs/casdoor-page-configuration.md
```
