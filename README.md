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
https://happy-assets.pages.dev
https://assets.happy-token.cn
```

`assets.happy-token.cn` is attached as a Cloudflare Pages custom domain. Use
`happy-assets.pages.dev` until the custom domain status becomes active.

Casdoor configuration instructions:

```text
docs/casdoor-page-configuration.md
```
