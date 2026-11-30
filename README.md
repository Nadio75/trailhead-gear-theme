# Trailhead Gear — Cards That Tell the Truth

A custom Shopify theme for Trailhead Gear, an outdoor and hiking equipment store. The theme focuses on accurate variant-level pricing and inventory badges, reusable product cards, paginated collection pages, an inventory audit page, and related products.

## 1. Run it

### Requirements

- Node.js 22.12 or newer
- Shopify CLI 5.0.1
- Git
- Visual Studio Code
- Shopify Liquid VS Code extension
- Access to the Trailhead Gear development store

### Start the development preview

Clone the repository and open the theme directory:

```powershell
git clone https://github.com/Nadio75/trailhead-gear-theme.git
cd trailhead-gear-theme
```

Start the preview against the development store:

```powershell
shopify theme dev --store=trailhead-gear-uitwigth.myshopify.com
```

The development store is password-protected. Enter the storefront password when prompted. The password must be shared privately with the reviewer and must never be committed to the repository.

### Product source

The store contains 30 active products and 54 variants imported from the instructor-provided `trailhead-gear-products.csv` file.

The store uses South African rand (ZAR) for product prices.

### Collections

| Collection | Automated condition | Expected contents |
|---|---|---|
| Camping | Product tag is `camping` | 16 products |
| Footwear | Product type is `Boots` | 4 products |
| Coming soon | No matching products | Empty-state demonstration |

Two products have real product photographs with alt text. The other products intentionally have no uploaded product photograph, allowing the placeholder behaviour to be demonstrated.

---

## 2. Theme decisions

### Question 1 — Which variant does a card describe?

Every product card uses:

```liquid
product.selected_or_first_available_variant
```

The selected variant is the single source for the card's price, compare-at price, availability and inventory badges. The card must not combine the price of one variant with the stock status of another.

Examples:

- **Summit Down Jacket:** Size S is sold out, so the selected first available variant is M. The card describes size M, priced at R2,499, with 2 left.
- **Fynbos Fleece:** The first available variant is S at R999. Size L is discounted from R999 to R799. The card only displays the sale when the variant it describes is the discounted size.

This keeps the price and badges consistent with the same variant.

### Question 2 — Stock and badge rules

| Inventory situation | Expected card display |
|---|---|
| Tracked inventory, 1 left, deny selling past zero | Only 1 left |
| Tracked inventory, 4 left, deny selling past zero | Only 4 left |
| Tracked inventory, 5 left, deny selling past zero | No low-stock badge |
| Tracked inventory, 0 left, deny selling past zero | Sold out |
| Inventory not tracked | No stock badge |
| Zero stock, continue selling | No sold-out or low-stock badge |
| On sale and low stock | Sale, followed by Only N left |

A card can display two badges when both conditions apply. Sale appears before the low-stock badge.

The low-stock rule requires all of the following:

- Inventory is tracked.
- The inventory policy is `deny`.
- The variant is available.
- The quantity is greater than zero and strictly less than five.

A sold-out variant must not also be described as low stock. A variant that can be back-ordered remains available and must not be labelled sold out.

### Question 3 — Where does the low-stock threshold live?

The threshold is five. Low stock means a quantity from one through four.

The threshold is defined once in:

`snippets/product-badges.liquid`

If the rule changes from under five to under three, only this snippet needs to change. The card, product page and audit page all reuse the same badge snippet instead of implementing their own inventory rules.

### Question 4 — Translation decisions

Shopper-facing text is stored in `locales/en.default.json`, not hardcoded in Liquid markup.

The translation keys cover:

- Sale, Sold out and Only N left badges.
- Jacket, Tent, Boots, Pack and Accessory category labels.
- Collection result ranges.
- Previous, Next and page labels.
- Empty collection message.
- Also in this collection heading.

The low-stock message uses one pluralised translation key with `one` and `other` forms. The collection result message receives the start, end and total values as translation variables.

### Question 5 — Responsive product images

The collection grid uses two columns on phones, three on tablets and four on larger screens.

| Screen | Approximate card width |
|---|---:|
| Phone | 50vw |
| Tablet | 33vw |
| Laptop/desktop | 25vw |

The image widths requested are 240, 360, 480, 720 and 960 pixels.

The responsive `sizes` value is:

```text
(min-width: 990px) 25vw, (min-width: 750px) 33vw, 50vw
```

The first four cards load eagerly to cover the first row on a four-column desktop layout. Remaining cards load lazily.

When a product has no featured image, the card uses Shopify's `placeholder_svg_tag` rather than displaying a broken image.

### Question 6 — Theme file architecture

| File or folder | Responsibility |
|---|---|
| `layout/` | Overall page layout |
| `templates/` | JSON page templates |
| `templates/collection.audit.json` | Alternate inventory audit template |
| `sections/collection.liquid` | Collection heading, pagination and product grid |
| `sections/product.liquid` | Product details, selected variant and related products |
| `sections/collection-audit.liquid` | Inventory audit table |
| `snippets/product-card.liquid` | Reusable, documented product card |
| `snippets/product-badges.liquid` | Shared sale, sold-out and low-stock rules |
| `locales/en.default.json` | Shopper-facing translations |
| `config/` | Theme settings and configuration |
| `assets/` | Theme styles, scripts and static assets |

The audit page uses `templates/collection.audit.json` as an alternate collection template. This keeps inventory information separate from the normal customer-facing collection page. It is available at:

`/collections/all?view=audit`

An alternate template is appropriate because the audit is a different presentation of a collection, not a replacement for the normal collection page.

### Question 7 — Git workflow

Development takes place on the `assignment-13-1` branch. The GitHub repository is:

`https://github.com/Nadio75/trailhead-gear-theme`

The Shopify-connected `main` branch represents the merchant-connected theme. Assignment development is kept separate and is submitted through a pull request into `main`.

Before pushing or opening a pull request:

1. Check the current branch and working tree.
2. Fetch the latest remote changes.
3. Bring relevant `main` changes into `assignment-13-1`.
4. Review the resulting Git history and merchant changes.
5. Run Theme Check.
6. Review the final diff.
7. Push the assignment branch and open a pull request into `main`.

Work must not be pushed directly to `main`.

#### Merchant edit and integration

The merchant saved a custom heading colour through the Shopify Theme Editor on the connected `main` theme.

Shopify created commit:

`48a06c0 — Update from Shopify for theme trailhead-gear-theme/main by Nadio Maja`

The verified custom CSS is:

```css
h1 {
  color: #166534;
}
```

This merchant change was found in `templates/index.json` and was preserved when `assignment-13-1` was rebased onto `origin/main`.

The assignment branch history retains the Shopify commit as an ancestor. The heading colour change was verified in the rebased branch.

The page-width merchant setting must also be verified before claiming that both requested merchant settings have been demonstrated.

---

## 3. Legacy badge analysis

The previous developer's implementation relied on an old badge snippet and the deprecated `include` tag.

### Legacy badge snippet

```liquid
{% if current_variant.compare_at_price > current_variant.price %}
  {% assign badge_text = 'SALE!' %}
{% elsif product.available == false %}
  {% assign badge_text = 'Sold out' %}
{% elsif current_variant.inventory_quantity < 5 %}
  {% assign badge_text = 'Low stock' %}
{% endif %}

{% if badge_text %}
  <span class="badge">{{ badge_text }}</span>
{% endif %}
```

The old collection page called it using:

```liquid
{% for product in collection.products %}
  {% assign current_variant = product.selected_or_first_available_variant %}
  {% include 'badge' %}
{% endfor %}
```

### Problems with the legacy implementation

1. **The badge variable is not reset for every product.**
   `badge_text` can retain its previous value. If the first product is on sale, it assigns `SALE!`. A later product that does not meet any condition may still display `SALE!`. This is why the problem can appear only after the first product on sale. The old `include` shares variable scope with the caller.

2. **It checks product availability instead of the selected variant's availability.**
   `product.available` describes whether the product has an available variant, not necessarily whether the specific variant represented by the card is available. For example, a product can have a sold-out size while another size remains available. The badge can therefore describe the wrong variant.

3. **It treats every inventory quantity below five as low stock.**
   The old condition does not check whether inventory is tracked, whether the quantity is positive, or whether the inventory policy allows selling past zero. A zero quantity that can be back-ordered must not be labelled sold out or low stock. An untracked product must not use `inventory_quantity` as stock remaining.

4. **It does not handle the five-unit boundary correctly.**
   A quantity of zero is included by the `< 5` test. The intended low-stock range is one through four. A sold-out item should receive the Sold out badge instead.

5. **The `elsif` chain prevents simultaneous badges.**
   A variant that is both on sale and low in stock receives only the Sale badge. The required behaviour is to show both badges, with Sale first and Only N left second.

6. **The badge text is hardcoded.**
   `SALE!`, `Sold out` and `Low stock` are written directly in Liquid. This prevents proper translation and makes consistent wording harder to maintain.

7. **The snippet depends on variables from its caller.**
   The old `include` makes `product` and `current_variant` available through shared scope. The modern `render` tag isolates the snippet. The replacement must explicitly pass the values it needs, including the selected variant.

### Replacement approach

The new implementation uses `render` and explicitly passes the required product and variant data. The shared badge snippet receives the variant and independently renders the correct badges.

This makes the snippet reusable and prevents it from depending on variables leaking in from another template or snippet.

---

## 4. Implementation

### Reusable product card

`snippets/product-card.liquid` contains a LiquidDoc header with its description, typed parameters and example.

The card:

- Uses one selected variant for price and badges.
- Formats prices with Shopify's `money` filter.
- Displays the compare-at price only when that variant is on sale.
- Uses `image_url` and `image_tag` with responsive widths and sizes.
- Uses eager loading for the first row and lazy loading afterwards.
- Displays a placeholder when a product has no image.
- Uses `case` and `when` to translate the five supported product categories.
- Uses a sold-out modifier class to grey out the image.
- Escapes the product title and prevents long titles from breaking the grid.

### Shared product badges

`snippets/product-badges.liquid` is the single source of truth for badge decisions.

It handles Sale, Sold out and Only N left. The low-stock threshold is defined in this snippet, and the same snippet is rendered by the product card, product page and audit page.

### Collection grid

`sections/collection.liquid` displays any collection using reusable product cards.

It:

- Paginates 12 products per page.
- Displays the current result range and total.
- Shows pagination links only when more than one page exists.
- Uses a labelled navigation element.
- Displays an empty-state message for an empty collection.

The `/collections/all` collection contains 30 products and should display 12, 12 and 6 products across its three pages.

### Inventory audit page

The alternate audit page is available at:

`/collections/all?view=audit`

It displays the inventory details needed to compare each product's selected variant against the badge rules, including tracking, quantity, inventory policy, availability and rendered badges.

The audit uses the same badge snippet as the customer-facing product card. This prevents the audit and storefront from implementing different stock rules.

### Product page

`sections/product.liquid` displays badges and pricing for the selected variant.

It also includes an **Also in this collection** section, showing up to four other products from the product's first collection. The current product is excluded, and the heading is not displayed when there are no related products to show.

---

## 5. Testing and verification

### Theme Check

Run:

```powershell
shopify theme check
```

The final project check should report no offenses.

The project was checked with 43 files inspected and no offenses found after restoring the deliberate test changes.

### Deliberate Theme Check demonstrations

Each rule was deliberately broken, checked, and restored before the next test.

| Demonstration | Deliberate change | Observed result |
|---|---|---|
| TranslationKeyExists | Referenced a missing translation key | 1 error detected |
| DeprecatedTag | Replaced `render` with `include` | 1 warning detected |
| UnusedAssign | Added an unused variable | 1 warning detected |
| Missing product argument | Removed `product: product` from a render call | 0 offenses reported |

The missing argument test demonstrates an important limitation: terminal Theme Check did not validate that the required `product` parameter documented by the snippet was actually supplied by the caller.

The missing argument was therefore checked through code review and the storefront implementation, rather than relying on terminal Theme Check alone. LiquidDoc documentation and editor tooling can help identify these mistakes, but they should not replace reviewing render calls and testing the storefront.

All deliberate changes were restored. The final Theme Check run returned zero offenses.

### Browser and storefront checks

The following behaviours were tested in the storefront preview:

- Summit Down Jacket: Medium displays Only 2 left; Large with 9 units does not display a low-stock badge.
- Trail Runner: sale price R1,499, compare-at price R1,799 and Sale badge.
- Karoo Windbreaker: sold-out behaviour.
- Related products appear on the product page and exclude the current product.
- Variant selection updates the displayed price and badges.

### Additional checks

```powershell
git diff --check
git status --short
git branch --show-current
```

The final branch should be `assignment-13-1`, with no unintended uncommitted changes.

---

## 6. Known limitations and implementation notes

- Terminal Theme Check does not validate required, missing, unknown or incorrectly typed arguments passed to a snippet's `render` tag.
- Image width and height behaviour still needs to be checked in the actual storefront; Theme Check alone does not prove that responsive image choices are appropriate.
- A development theme is not a permanent backup. The Git repository is the durable copy of the theme.
- The storefront password is intentionally excluded from this repository.

## 7. Submission

The assignment is submitted through a pull request:

- **Repository:** `Nadio75/trailhead-gear-theme`
- **Source branch:** `assignment-13-1`
- **Target branch:** `main`

The pull request should include the preview link and evidence for the collection pages, empty collection, inventory audit, threshold change, product page, merchant edit and Git history, together with the four deliberate Theme Check demonstrations.

The final branch must pass Theme Check and contain no temporary test changes or storefront credentials.