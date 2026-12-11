# zenX

A universal commerce template and plugin collection for **Zen Cart 2.2.2**, built on Bootstrap 5.3 (vendored locally — no CDN). Mobile-first, accessible, override-based, with no core-file edits.

zenX is the storefront and toolkit built for a real working store and shared with the Zen Cart community. It works on its own, and the full feature set comes from the companion plugins below.

- **Project home (once published):** https://JimmyJNS.github.io/zenx/
- **Template repo:** [JimmyJNS/zenx-template](https://github.com/JimmyJNS/zenx-template) *(to be created — see [GITHUB-SETUP-CHECKLIST.md](../GITHUB-SETUP-CHECKLIST.md))*
- **Requires:** Zen Cart 2.2.2 (plugins: 2.2.0–2.2.2 unless noted; FreightQuote: 2.1.0+)

## Start here

1. **Install the template** — [zenx-template](https://github.com/JimmyJNS/zenx-template): copy `jns_bootstrap5/` into `includes/templates/`, copy the language files, then select **zenX** under Tools > Template Selection.
2. **Install zenX Template Settings** — [zenx-template-settings](https://github.com/JimmyJNS/zenx-template-settings): the settings panel for the template (branding, fonts, colours, toggles, calculators, reCAPTCHA, map, Ajax pop-up cart). Without it, the template runs on its defaults.
3. **Add the plugins you need** — each one installs on its own from Tools > Plugin Manager. See the list below.

## The template

| Repo | What it is |
|---|---|
| [zenx-template](https://github.com/JimmyJNS/zenx-template) | The zenX template itself (`jns_bootstrap5`, display name **zenX**). Draws the Product Tabs and Product Videos galleries, Collection Colors swatches, Ajax pop-up cart, quantity calculators, sale countdowns, Google Reviews badge, and more. |

## The plugins

| Repo | Version | What it does |
|---|---|---|
| [zenx-add-customer](https://github.com/JimmyJNS/zenx-add-customer) | v1.0.0 | Adds a Customers > Add Customer form to admin (core has none). |
| [zenx-additional-images](https://github.com/JimmyJNS/zenx-additional-images) | v1.0.0 | Admin gallery image manager: upload, reorder, make-main, import legacy `_01`/`_02` images. |
| [zenx-backup](https://github.com/JimmyJNS/zenx-backup) | v1.0.0 | Files + database backups from Tools > Backup, stored outside the web root, with scheduling and retention. |
| [zenx-barcode-labels](https://github.com/JimmyJNS/zenx-barcode-labels) | v1.0.0 | Print Code 128 barcode labels (Avery sheets or thermal rolls) from Tools > Barcode Labels. |
| [zenx-chatra-live-chat](https://github.com/JimmyJNS/zenx-chatra-live-chat) | v1.0.0 | Manages the Chatra live-chat widget (ID, position, colour, visibility). Needs a Chatra account. |
| [zenx-customer-tax-exempt](https://github.com/JimmyJNS/zenx-customer-tax-exempt) | v1.0.0 | Per-customer tax exemption (`ALL` or a list of tax descriptions). |
| [zenx-login-as-customer](https://github.com/JimmyJNS/zenx-login-as-customer) | v1.0.0 | Secure admin Login as Customer / Place Order, with allow-list, token, reason, and audit log. |
| [zenx-printable-catalog](https://github.com/JimmyJNS/zenx-printable-catalog) | v1.0.0 | Printable catalog / PDF builder by category and/or brand. |
| [zenx-product-tabs](https://github.com/JimmyJNS/zenx-product-tabs) | v1.0.0 | Admin manager for product-page tabs (Description, Reviews, Product Resources, Specifications). Storefront display needs the zenX template. |
| [zenx-product-videos](https://github.com/JimmyJNS/zenx-product-videos) | v1.0.0 | Admin manager for multiple product videos (uploads, YouTube/Vimeo, posters, ordering). Storefront display needs the zenX template. |
| [zenx-report-price](https://github.com/JimmyJNS/zenx-report-price) | v1.0.0 | Beat-a-Price / Report a Price form with validation, storage, and email notification. |
| [zenx-shipping-insurance](https://github.com/JimmyJNS/zenx-shipping-insurance) | v1.0.0 | Optional shipping insurance at checkout (order-total module `ot_insurance`). |
| [zenx-social-login](https://github.com/JimmyJNS/zenx-social-login) | v1.1.0 | Native OAuth/OIDC login — 13 providers, no OneAll or other intermediary. |
| [zenx-structured-data](https://github.com/JimmyJNS/zenx-structured-data) | v1.0.0 | Schema.org JSON-LD: Product, BreadcrumbList, Organization, LocalBusiness, FAQPage, Reviews, WebSite search. |
| [zenx-template-settings](https://github.com/JimmyJNS/zenx-template-settings) | v1.0.0 | Settings panel for the zenX template. **Requires the zenX template.** |
| [zenx-wholesale-address-book](https://github.com/JimmyJNS/zenx-wholesale-address-book) | v1.0.0 | Wholesale customers get a larger address book (default 100) while retail keeps the store limit. |
| [zenx-freightquote-shipping](https://github.com/JimmyJNS/zenx-freightquote-shipping) | v2.0.0 | Live LTL pallet-freight rates at cart estimate and checkout via the FreightQuote/Navisphere API. Quotes only, never books. GPL-3.0-or-later. |

Each repo has its own **README.md** and **INSTRUCTIONS.md** with full install steps, every setting, and day-to-day use.

## Template + plugins: how they fit together

- The **template** is the storefront. It works on its own.
- **Template Settings** is the template's control panel — it does nothing without the template.
- **Product Tabs** and **Product Videos** are admin data managers that work on any Zen Cart 2.2.x store, but shoppers only see the tabs/videos if the storefront template draws them — the zenX template does.
- Every other plugin is standalone: install it on any Zen Cart 2.2.x store, with or without the zenX template.

## Install order (recommended)

1. zenX template
2. zenX Template Settings
3. Any other plugins you want, in any order — none of them depend on each other.

## Support

Please report problems by opening an **Issue** on the repo for that plugin or template. Include your Zen Cart version, the plugin/template version, and the steps to reproduce the problem.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Pull requests are welcome — keep changes focused, test them on a clean Zen Cart install, and update INSTRUCTIONS.md if a setting changes.

## License

**Proposed license: GNU General Public License v2.0** (the same licence Zen Cart itself uses) — see [LICENSE](LICENSE). This license has **not been confirmed yet**; it is the proposal for the project owner to confirm before the first public release. Exception: FreightQuote LTL Shipping is GPL-3.0-or-later (see its own repo).
