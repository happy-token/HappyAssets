# Casdoor 页面品牌配置指南

本文档说明如何把 HappyAssets 里的 Logo、Favicon、背景图和 CSS 配置到 Casdoor。

## 资产地址

Cloudflare Pages 默认地址：

```text
https://happy-assets.pages.dev/auth/logo.svg
https://happy-assets.pages.dev/auth/favicon.svg
https://happy-assets.pages.dev/auth/login-bg.svg
https://happy-assets.pages.dev/auth/login-bg-mobile.svg
https://happy-assets.pages.dev/auth/snippets/form.css
https://happy-assets.pages.dev/auth/snippets/form-mobile.css
https://happy-assets.pages.dev/auth/snippets/side-panel.html
```

如果后续绑定自定义域名 `assets.happy-token.cn`，可改用：

```text
https://assets.happy-token.cn/auth/logo.svg
https://assets.happy-token.cn/auth/favicon.svg
https://assets.happy-token.cn/auth/login-bg.svg
https://assets.happy-token.cn/auth/login-bg-mobile.svg
```

## 配置 Application 基础品牌

进入 Casdoor 管理后台：

```text
https://auth.happy-token.cn
```

打开：

```text
Applications -> 选择目标应用 -> Basic
```

建议填写：

```text
Display name: Happy Token
Logo: https://happy-assets.pages.dev/auth/logo.svg
Title: Happy Token
Favicon: https://happy-assets.pages.dev/auth/favicon.svg
Home: 对应业务首页，例如 https://image.happy-token.cn
Description: Secure access for Happy Token services.
```

如果是 HappyImage 应用，`Home` 建议填：

```text
https://image.happy-token.cn
```

## 配置登录页背景和样式

继续打开：

```text
Applications -> 选择目标应用 -> UI Customization
```

填写：

```text
Background URL: https://happy-assets.pages.dev/auth/login-bg.svg
Background URL Mobile: https://happy-assets.pages.dev/auth/login-bg-mobile.svg
Form position: Center
Theme: Custom
Primary color: #2563EB
Border radius: 10
```

`Custom CSS` 填入 `public/auth/snippets/form.css` 的内容。

`Custom CSS Mobile` 填入 `public/auth/snippets/form-mobile.css` 的内容。

如果希望登录框旁边出现品牌介绍区：

```text
Form position: Enable side panel
Side panel HTML: 填入 public/auth/snippets/side-panel.html 的内容
```

注意：`side-panel.html` 里默认引用的是 `https://happy-assets.pages.dev`。如果绑定了自定义域名，需要把里面的 URL 替换成 `https://assets.happy-token.cn`。

## 验证

保存后用无痕窗口打开业务登录页，确认：

```text
Logo 正常显示
浏览器 tab 图标正常显示
桌面背景正常显示
手机宽度下移动背景正常显示
登录按钮和输入框样式正常
```

也可以先直接访问资产 URL：

```bash
curl -I https://happy-assets.pages.dev/auth/logo.svg
curl -I https://happy-assets.pages.dev/auth/login-bg.svg
```

期望返回 `200`，并且 `content-type` 是 `image/svg+xml`。

## 更新素材

素材更新后重新部署：

```bash
cd ~/workspace/HappyAssets
npm run deploy:prod
```

因为 `/auth/*` 配置了长期缓存，更新已有文件可能被浏览器缓存。重要更新建议换文件名，例如：

```text
logo-v2.svg
login-bg-v2.svg
```

然后在 Casdoor 后台同步改 URL。
