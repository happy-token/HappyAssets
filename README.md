# HappyAssets

Static brand assets for Happy Token services.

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
https://assets.happy-token.cn
https://happy-assets.pages.dev
```

Casdoor configuration instructions:

```text
docs/casdoor-page-configuration.md
```
