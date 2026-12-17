# Mage2Expert Maintenance Page – Hyvä Compatibility

Makes [Mage2Expert Maintenance Page](https://magentoexpert.co.in/extensions/maintenance.html) look and work
the same on stores that use the [Hyvä Theme](https://www.hyva.io/).

The base module stays responsible for all features and admin settings. Hyvä does not compile Luma LESS, so
without this module the maintenance page is shown unstyled on Hyvä. This module adds the page's styles to
Hyvä's Tailwind build and registers its scripts for Hyvä's Content Security Policy.

## Requirements

- Magento Open Source / Adobe Commerce 2.4.4 or later, PHP 8.1 – 8.5
- [Mage2Expert Maintenance Page](https://magentoexpert.co.in/extensions/maintenance.html)
  (`mage2expert/module-maintenance`) 1.x
- Hyvä Theme with `hyva-themes/magento2-compat-module-fallback`

## Installation

```bash
composer require mage2expert/hyva-compat-maintenance
bin/magento setup:upgrade
bin/magento setup:di:compile          # production mode
bin/magento hyva:config:generate
```

Then rebuild your Hyvä theme's CSS so the module's styles are included:

```bash
cd app/design/frontend/<Vendor>/<theme>/web/tailwind
npm run build
```

In production mode, finish with `bin/magento setup:static-content:deploy` and `bin/magento cache:flush`.

## What it supports on Hyvä

Everything configured under **Stores → Configuration → Magento Expert → Maintenance Page**:

- Full-screen maintenance page with your logo, heading and description, and the HTTP status code you set
- Bundled backgrounds, your own background image, background and text colours, and custom CSS
- Countdown timer
- "Get notified" newsletter sign-up form
- Social links
- Works with Hyvä's Content Security Policy (strict CSP) mode

## How it works

The module registers with Hyvä's compatibility module fallback, so on Hyvä themes its `maintenance.phtml`
is used instead of the base module's template, and `view/frontend/tailwind/module.css` (a CSS version of the
base module's LESS, scoped to the maintenance page) is compiled into the Hyvä theme's styles. Luma themes
keep using the base module unchanged.

## Support

Magento Expert – <https://magentoexpert.co.in> – sukumargorai@gmail.com
