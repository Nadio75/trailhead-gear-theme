<h1 align="center" style="position: relative;">
  <br>
    <img src="./assets/shoppy-x-ray.svg" alt="logo" width="200">
  <br>
  Shopify Skeleton Theme
</h1>

A minimal, carefully structured Shopify theme designed to help you quickly get started. Designed with modularity, maintainability, and Shopify's best practices in mind.

<p align="center">
  <a href="./LICENSE.md"><img src="https://img.shields.io/badge/License-MIT-green.svg" alt="License"></a>
  <a href="./actions/workflows/ci.yml"><img alt="CI" src="https://github.com/Shopify/skeleton-theme/actions/workflows/ci.yml/badge.svg"></a>
</p>

## Getting started

### Prerequisites

Before starting, ensure you have the latest Shopify CLI installed:

- [Shopify CLI](https://shopify.dev/docs/api/shopify-cli) – helps you download, upload, preview themes, and streamline your workflows

If you use VS Code:

- [Shopify Liquid VS Code Extension](https://shopify.dev/docs/storefronts/themes/tools/shopify-liquid-vscode) – provides syntax highlighting, linting, inline documentation, and auto-completion specifically designed for Liquid templates

### Clone

Clone this repository using Git or Shopify CLI:

```bash
git clone git@github.com:Shopify/skeleton-theme.git
# or
shopify theme init
```

### Preview

Preview this theme using Shopify CLI:

```bash
shopify theme dev
```

## Theme architecture

```bash
.
├── assets          # Stores static assets (CSS, JS, images, fonts, etc.)
├── blocks          # Reusable, nestable, customizable UI components
├── config          # Global theme settings and customization options
├── layout          # Top-level wrappers for pages (layout templates)
├── locales         # Translation files for theme internationalization
├── sections        # Modular full-width page components
├── snippets        # Reusable Liquid code or HTML fragments
└── templates       # Templates combining sections to define page structures
```

To learn more, refer to the [theme architecture documentation](https://shopify.dev/docs/storefronts/themes/architecture).

### Templates

[Templates](https://shopify.dev/docs/storefronts/themes/architecture/templates#template-types) control what's rendered on each type of page in a theme.

The Skeleton Theme scaffolds [JSON templates](https://shopify.dev/docs/storefronts/themes/architecture/templates/json-templates) to make it easy for merchants to customize their store.

None of the template types are required, and not all of them are included in the Skeleton Theme. Refer to the [template types reference](https://shopify.dev/docs/storefronts/themes/architecture/templates#template-types) for a full list.

### Sections

[Sections](https://shopify.dev/docs/storefronts/themes/architecture/sections) are Liquid files that allow you to create reusable modules of content that can be customized by merchants. They can also include blocks which allow merchants to add, remove, and reorder content within a section.

Sections are made customizable by including a `{% schema %}` in the body. For more information, refer to the [section schema documentation](https://shopify.dev/docs/storefronts/themes/architecture/sections/section-schema).

### Blocks

[Blocks](https://shopify.dev/docs/storefronts/themes/architecture/blocks) let developers create flexible layouts by breaking down sections into smaller, reusable pieces of Liquid. Each block has its own set of settings, and can be added, removed, and reordered within a section.

Blocks are made customizable by including a `{% schema %}` in the body. For more information, refer to the [block schema documentation](https://shopify.dev/docs/storefronts/themes/architecture/blocks/theme-blocks/schema).

## Schemas

When developing components defined by schema settings, we recommend these guidelines to simplify your code:

- **Single property settings**: For settings that correspond to a single CSS property, use CSS variables:

  ```liquid
  <div class="collection" style="--gap: {{ block.settings.gap }}px">
    ...
  </div>

  {% stylesheet %}
    .collection {
      gap: var(--gap);
    }
  {% endstylesheet %}

  {% schema %}
  {
    "settings": [{
      "type": "range",
      "label": "gap",
      "id": "gap",
      "min": 0,
      "max": 100,
      "unit": "px",
      "default": 0,
    }]
  }
  {% endschema %}
  ```

- **Multiple property settings**: For settings that control multiple CSS properties, use CSS classes:

  ```liquid
  <div class="collection {{ block.settings.layout }}">
    ...
  </div>

  {% stylesheet %}
    .collection--full-width {
      /* multiple styles */
    }
    .collection--narrow {
      /* multiple styles */
    }
  {% endstylesheet %}

  {% schema %}
  {
    "settings": [{
      "type": "select",
      "id": "layout",
      "label": "layout",
      "values": [
        { "value": "collection--full-width", "label": "t:options.full" },
        { "value": "collection--narrow", "label": "t:options.narrow" }
      ]
    }]
  }
  {% endschema %}
  ```

## CSS & JavaScript

For CSS and JavaScript, we recommend using the [`{% stylesheet %}`](https://shopify.dev/docs/api/liquid/tags#stylesheet) and [`{% javascript %}`](https://shopify.dev/docs/api/liquid/tags/javascript) tags. They can be included multiple times, but the code will only appear once.

### `critical.css`

The Skeleton Theme explicitly separates essential CSS necessary for every page into a dedicated `critical.css` file.

## Contributing

We're excited for your contributions to the Skeleton Theme! This repository aims to remain as lean, lightweight, and fundamental as possible, and we kindly ask your contributions to align with this intention.

Visit our [CONTRIBUTING.md](./CONTRIBUTING.md) for a detailed overview of our process, guidelines, and recommendations.

## License

Skeleton Theme is open-sourced under the [MIT](./LICENSE.md) License.



---

# Trailhead Gear

Custom Shopify theme for Trailhead Gear, an outdoor and hiking equipment store.

## Run it

### Requirements

- Node.js 22.12 or newer
- Shopify CLI 5.0.1
- Shopify Liquid VS Code extension
- Access to the Trailhead Gear Shopify development store

### Start the development preview

From the theme directory, run:

```powershell
shopify theme dev --store=trailhead-gear-uitwigth.myshopify.com
```

The development store is password-protected. Enter the storefront password when requested. Never commit or publish the password.

### Product source

The store's 30 products and 54 variants were imported from the instructor-provided `trailhead-gear-products.csv` file.

## Theme decisions

### 1. Which variant does a card describe?

Every card uses `product.selected_or_first_available_variant`. The displayed price, compare-at price and badges all come from that same variant.

- **Summit Down Jacket:** Size S is sold out, so the first available variant is M. The card describes size M, priced at R2,499, with 2 left.
- **Fynbos Fleece:** The first available variant is S at R999, so the default card does not show a Sale badge. Size L is discounted from R999 to R799, so a card describing L should show Sale.

This prevents a card from combining the price of one size with the sale or inventory status of another.

### 2. Stock and badge rules

| Inventory situation | Card display |
|---|---|
| Tracked, 1 left, deny selling past zero | Only 1 left |
| Tracked, 4 left, deny selling past zero | Only 4 left |
| Tracked, 5 left, deny selling past zero | No low-stock badge |
| Tracked, 0 left, deny selling past zero | Sold out |
| Inventory not tracked | No stock badge |
| Tracked, 0 left, continue selling | No stock badge; available for back-order |
| On sale and low stock | Sale, then Only N left |

A card can show two badges when both conditions apply. Sale appears first, followed by the low-stock badge.

The low-stock condition requires tracked inventory, a deny policy and a quantity from 1 to 4. A sold-out variant is not labelled low stock.

### 3. Low-stock threshold

The threshold is 5, meaning low stock is strictly below 5 and above zero.

The threshold will live in one place in `snippets/product-badges.liquid`. If the threshold changes from under 5 to under 3, only that snippet needs to change.

### 4. Translation decisions

Shopper-facing text belongs in `locales/en.default.json`, not directly in Liquid markup.

Translation keys will cover:

- Badge labels: Sale, Sold out and Only N left.
- Product categories: Jacket, Tent, Boots, Pack and Accessory.
- Collection results: Showing X–Y of Z.
- Collection pagination: Previous, Next and page labels.
- Empty collection message.
- Product page related-products heading: Also in this collection.

The low-stock message uses one pluralised translation key with `one` and `other` forms. The showing-results message uses values for the first item, last item and total count.

### 5. Responsive card images

The collection grid will use two columns on phones, three on tablets and four on larger screens.

| Screen | Approximate card width |
|---|---:|
| Phone | 50vw |
| Tablet | 33vw |
| Laptop/desktop | 25vw |

Image widths requested: 240, 360, 480, 720 and 960 pixels.

The responsive `sizes` value will be:

`(min-width: 990px) 25vw, (min-width: 750px) 33vw, 50vw`

The first four cards will load eagerly to cover the first row on a four-column desktop layout. Remaining cards will load lazily.

When a product has no featured image, the card will display a Shopify placeholder SVG rather than a broken image.

### 6. Theme file architecture

| File or folder | Responsibility |
|---|---|
| `layout/` | Overall page layout |
| `templates/` | JSON page templates, including the alternate audit template |
| `sections/collection.liquid` | Collection heading, pagination and product grid |
| `sections/product.liquid` | Product details, selected variant and related products |
| `sections/` audit section | Inventory audit table |
| `snippets/product-card.liquid` | Reusable, documented product card |
| `snippets/product-badges.liquid` | Single source of truth for sale and inventory badges |
| `locales/en.default.json` | Shopper-facing translated text |
| `config/` | Theme settings and merchant customisation values |

The inventory audit will use `templates/collection.audit.json` as an alternate collection template. This keeps audit information separate from the normal customer-facing collection page. It can be accessed through `/collections/all?view=audit` without changing the standard collection template.

### 7. Git workflow

Development work takes place on the `assignment-13-1` branch. The `main` branch is connected to the unpublished Shopify theme.

Before pushing or opening a pull request:

1. Check the working tree and commit local changes.
2. Pull or fetch the latest changes from `main`.
3. Merge or rebase `main` into `assignment-13-1` when required.
4. Preserve merchant theme-editor commits and their settings in `config/settings_data.json`.
5. Run Theme Check and review the final changes.
6. Push the assignment branch and open a pull request into `main`.

Work should not be pushed directly to `main`.

### 8. Theme Check limitations

Theme Check helps identify Liquid and theme problems, including missing translation keys, deprecated tags and unused assignments.

The terminal Theme Check does not validate whether every argument required by a rendered snippet has been passed correctly. A missing `product` argument can therefore escape the CLI check.

Render arguments will also be reviewed manually in the code, using LiquidDoc documentation and storefront preview testing. The final theme must pass `shopify theme check` without disabling rules or leaving offenses unresolved.
