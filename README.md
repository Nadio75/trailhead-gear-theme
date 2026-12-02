# Trailhead Gear ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Â Cards That Tell the Truth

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

### Question 1 ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Â Which variant does a card describe?

Every product card uses:

```liquid
product.selected_or_first_available_variant
```

The selected variant is the single source for the card's price, compare-at price, availability and inventory badges. The card must not combine the price of one variant with the stock status of another.

Examples:

- **Summit Down Jacket:** Size S is sold out, so the selected first available variant is M. The card describes size M, priced at R2,499, with 2 left.
- **Fynbos Fleece:** The first available variant is S at R999. Size L is discounted from R999 to R799. The card only displays the sale when the variant it describes is the discounted size.

This keeps the price and badges consistent with the same variant.

### Question 2 ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Â Stock and badge rules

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

### Question 3 ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Â Where does the low-stock threshold live?

The threshold is five. Low stock means a quantity from one through four.

The threshold is defined once in:

`snippets/product-badges.liquid`

If the rule changes from under five to under three, only this snippet needs to change. The card, product page and audit page all reuse the same badge snippet instead of implementing their own inventory rules.

### Question 4 ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Â Translation decisions

Shopper-facing text is stored in `locales/en.default.json`, not hardcoded in Liquid markup.

The translation keys cover:

- Sale, Sold out and Only N left badges.
- Jacket, Tent, Boots, Pack and Accessory category labels.
- Collection result ranges.
- Previous, Next and page labels.
- Empty collection message.
- Also in this collection heading.

The low-stock message uses one pluralised translation key with `one` and `other` forms. The collection result message receives the start, end and total values as translation variables.

### Question 5 ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Â Responsive product images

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

### Question 6 ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Â Theme file architecture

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

### Question 7 ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Â Git workflow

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

`48a06c0 ÃƒÂ¢Ã¢â€šÂ¬Ã¢â‚¬Â Update from Shopify for theme trailhead-gear-theme/main by Nadio Maja`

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


### Assignment 13.2 - Editor decisions

These decisions guide the design of the theme blocks, colour schemes and Trail-ready section. The goal is to let a merchant build and rearrange a homepage through the Shopify Theme Editor without needing to edit code.

#### 1. Block settings and empty states

| Block | Settings | Empty-state behaviour |
|---|---|---|
| Heading | Heading text and heading size | Renders nothing when the heading is blank |
| Text | Text content, text style and alignment | Renders nothing when the content is blank |
| Image | Image selection and alternative text | Renders nothing when no image is selected |
| Button | Label and link destination | Renders nothing when either is missing |
| Stat | Value and label | Renders nothing when the value or label is missing |
| Gear pick | Product selection | Renders nothing when no product is selected |

Empty blocks must not leave blank boxes or unnecessary spacing on the storefront. In the Theme Editor, `request.design_mode` will be used to show a helpful placeholder or instruction where appropriate.

#### 2. Where blocks can be used

The Trail-ready section accepts theme blocks. The existing group theme block can contain nested theme blocks, allowing merchants to place stat blocks together in a row or column.

Heading, text, image and button blocks provide general homepage content. Stat blocks are intended to be placed inside groups. Gear pick blocks display a selected product using the reusable product-card implementation from Assignment 13.1, including its product badges.

Blocks will not be made private unless they are internal implementation components that merchants should not add directly.

#### 3. Colour schemes

The theme will provide two named colour schemes through a theme-wide `color_scheme_group`:

- **Trail Light:** background `#F0F4ED`, text `#1C2922`, button `#245B45`, button text `#FFFFFF`.
- **Night Camp:** background `#142D27`, text `#FFFFFF`, button `#D6E8A5`, button text `#142D27`.

The selected scheme controls the section's background, text and button colours. Text and button combinations must maintain a contrast ratio of at least 4.5:1.

The existing `background_color` and `foreground_color` settings will be retained for compatibility with existing theme settings. New homepage sections will use the colour scheme system.

#### 4. Layout options

Trail-ready will provide at least two layouts:

- **Stacked:** content appears vertically in one column.
- **Split:** content is arranged in two areas, suitable for image-and-text content.

Settings that only apply to the split layout, such as image position, will only appear when that layout is selected. This keeps the editor simple and avoids showing irrelevant controls.

Spacing will be configurable through section settings rather than hard-coded into individual content blocks.

#### 5. Presets and starting configurations

Trail-ready will include at least two presets:

- **Trail Stats:** starts with a group containing three stat blocks.
- **Image and Story:** starts with an image block, text block and button block.

Presets provide useful starting layouts when a merchant adds a section. Merchants can then edit, remove, add and rearrange the blocks through the Theme Editor.

#### 6. Restrictions

The section heading is a fixed part of the section structure. The merchant can edit its text or hide it, but cannot remove it as a block or move it independently.

The section will have a maximum of 12 merchant-managed blocks. This provides enough flexibility for typical homepage content while keeping the section manageable in the editor. Shopify's platform limits will also be respected.

#### 7. Setting IDs and saved values

Setting IDs are treated as part of the theme's compatibility contract. Once merchants have saved values against an ID, that ID must not be renamed or removed.

Future changes must preserve existing IDs. If a new setting is needed, it will receive a new unique ID. Changes to the appearance or presentation of a setting must not unnecessarily change the ID that stores its value.

This policy protects merchant customisations when the theme is updated.

#### 8. Theme Check and manual testing

Theme Check will be used to identify issues such as invalid Liquid, missing block references, invalid schema targets and missing schema translation keys.

Theme Check cannot verify every merchant experience or detect every backwards-compatibility problem. In particular, changing a setting ID may cause saved merchant values to stop appearing without Theme Check reporting an error.

Manual testing will therefore include:

- Adding and removing sections and blocks in the Shopify Theme Editor.
- Editing settings and checking that changes appear on the storefront.
- Testing empty blocks in both the editor and storefront.
- Testing nested stat blocks and both section layouts.
- Checking desktop and mobile layouts.
- Checking colour contrast.
- Comparing saved setting IDs and merchant page data before and after changes.
- Independent partner testing was planned but not conducted. The developer-led review and its limitations are recorded in docs/developer-usability-review.md and docs/partner-usability-test.md.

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

## 7. Assignment 13.1 submission (historical)

The assignment is submitted through a pull request:

- **Repository:** `Nadio75/trailhead-gear-theme`
- **Source branch:** `assignment-13-1`
- **Target branch:** `main`

The pull request should include the preview link and evidence for the collection pages, empty collection, inventory audit, threshold change, product page, merchant edit and Git history, together with the four deliberate Theme Check demonstrations.

The final branch must pass Theme Check and contain no temporary test changes or storefront credentials.

---

## 8. Assignment 13.2 - Implementation, verification and submission

### Theme Editor implementation

Assignment 13.2 adds merchant-editable homepage content through the Shopify Theme Editor.

The implementation includes:

- Trail-ready section with stacked and split layouts.
- Contained and full-width section options.
- Configurable top and bottom spacing.
- Trail Light and Night Camp colour schemes.
- Heading, text, image, button, stat and Gear Pick theme blocks.
- Nested stat blocks inside a group.
- Trail Stats and Image and Story presets.
- Reusable product-card rendering for Gear Pick.

### Responsive design

The desktop and mobile previews were inspected in the Shopify Theme Editor.

A mobile-specific adjustment was added to `blocks/stat.liquid` so that statistic values such as `1.6 kg`, `50 L` and `100 km` fit on one line at mobile widths. Desktop typography remains unchanged.

### Verification results

| Check | Result | Evidence |
|---|---|---|
| Shopify Theme Check | Passed: 49 files, zero offenses | Terminal output |
| Trail Light colour scheme | Verified | Theme Editor preview |
| Night Camp colour scheme | Verified | Theme Editor preview |
| Stacked and Split layouts | Visually verified | Theme Editor preview |
| Trail Stats preset | Verified | Theme Editor preview |
| Image and Story preset | Verified | Theme Editor preview |
| Gear Pick product display | Verified | Daypack 25 L, R899.00 |
| Nested stat block rendering | Verified | Three statistics displayed |
| Desktop layout | Verified | Desktop preview screenshots |
| Mobile layout | Verified | Mobile preview screenshots |
| Mobile statistic responsiveness | Verified | Updated mobile preview |

### Compatibility and saved settings

The existing `config/settings_schema.json` was not changed. The legacy `background_color` and `foreground_color` setting definitions remain present.

The Shopify-generated comment at the beginning of `config/settings_data.json` was removed because JSON does not support comments. The remaining JSON was validated, and Shopify Theme Check passed afterward.

### Usability review and limitations

The review was developer-led. Independent partner testing was not conducted.

The following checks remain incomplete:

- Empty-state behaviour has not been fully tested.
- Changing the Gear Pick product selection and verifying the resulting storefront update has not been independently tested.

The review records are available in:

- `docs/developer-usability-review.md`
- `docs/partner-usability-test.md`
- `docs/issue-log.md`

### Assignment 13.2 submission

- **Repository:** `Nadio75/trailhead-gear-theme`
- **Source branch:** `assignment-13-2`
- **Target branch:** `main`
- **Shopify theme:** Unpublished draft theme `190732009547`

Before submitting:

1. Run `shopify theme check`.
2. Run `git diff --check`.
3. Confirm the current branch is `assignment-13-2`.
4. Review all changed files and remove temporary test artifacts.
5. Commit the completed Assignment 13.2 work.
6. Push the branch and create a pull request targeting `main`.
7. Include desktop and mobile Theme Editor screenshots as evidence.

Do not publish the draft theme as part of this submission.

---

## 9. Assignment 13.3 - Custom data decisions

### Question 1 - Metafield and metaobject choices

The specifications belong to individual products, so weight, waterproof rating and materials will be product metafields.

| Namespace and key | Shopify type | Validation | Reason |
|---|---|---|---|
| `custom.weight` | Weight | Minimum 0 kg; maximum 50 kg | Stores the shopper-facing product weight as a proper measurement, not plain text. The zero minimum permits small positive weights such as 20 g and 90 g while rejecting negative values. |
| `custom.waterproof_rating` | Single line text | Preset choices: Not waterproof, Water-resistant, Waterproof 10 000 mm, Waterproof 20 000 mm | Restricts ratings to consistent values that can also be used by storefront filters. |
| `custom.materials` | List of single line text | Each list item is a separate material | Allows products to contain multiple materials without storing them as one long text value. |
| `custom.size_chart` | Metaobject reference | Restricted to the Size chart definition | Allows multiple products to share one chart instead of duplicating chart data. |

The product's existing shipping weight is not a replacement for `custom.weight`. Shipping weight is associated with a variant and is used for fulfilment and courier calculations. The new product metafield is a shopper-facing specification that can be displayed consistently on the product page, product card and other storefront experiences.

The weight metafield uses Shopify's Weight type, not Dimension or plain text. Through the Admin API, its value is sent as a JSON string, for example `{"value":1.6,"unit":"kilograms"}`. The unit must use Shopify's supported unit spelling, such as `grams` or `kilograms`. Liquid will format the stored measurement as a readable value such as `1.6 kg` or `420 g`.

All definitions will have Storefronts access enabled.

### Question 2 - Shared Size chart metaobject

The `Size chart` metaobject contains:

- `title`: single line text, identifying the chart.
- `sizes`: list of single line text, containing the size labels.
- `chest`: list of single line text, containing chest measurements.
- `waist`: list of single line text, containing waist measurements.
- `hips`: list of single line text, containing hip measurements.
- `foot_length`: list of single line text, containing foot-length measurements.

The measurement lists align with the corresponding entries in `sizes`. Jacket charts use the chest, waist and hips fields. Boot charts use foot length.

The Size chart definition and entries were created in Shopify Admin. A Size chart metaobject was also created through the Admin API, published with ACTIVE status, and linked to both Ridgeline Rain Jacket and Summit Down Jacket through `custom.size_chart`. A follow-up query confirmed that both products reference the same metaobject ID and handle. The product reference is restricted to the Size chart definition.

A published entry is required for storefront access when the definition uses publishable entries. The shared-entry demonstration was completed by changing the M-size chest measurement from 101 cm to 102 cm in Jackets API Size Chart through Shopify Admin. Both Ridgeline Rain Jacket and Summit Down Jacket displayed the updated 102 cm measurement after that single edit. No product records or theme code needed to be changed. The measurement is illustrative test data, not manufacturer-verified sizing.

### Question 3 - Product page behaviour

The product page handles complete, partial and missing specifications intentionally.

- **Trek Pack 45 L:** displays its weight, waterproof rating and materials. It has no linked size chart.
- **Camp Slide:** displays its weight, waterproof rating and materials. Missing specifications are omitted.
- **Trail Map: Drakensberg North:** displays its corrected weight of 60 g. Waterproof rating, materials and size chart are absent. The page displays only the available weight specification.

The temporary empty-check demonstration showed why the Liquid conditions are necessary: when the checks were removed, blank Waterproof rating and Materials rows appeared on the Trail Map page. The original snippet was restored and pushed to the unpublished draft theme. With the checks restored, missing values do not create empty rows or an empty specifications container.

### Question 4 - Liquid and dynamic sources

Liquid renders the product specifications because the product page needs consistent formatting, conditional display, a materials list and a size chart table read through the product's metaobject reference.

The Assignment 13.2 stat block uses a dynamic source connected to `custom.weight`. This avoids typing a fixed value such as `1.6 kg` into the block. The Assignment 13.1 product card also reads the same product metafield so the collection grid displays the current weight.

This shared data source was verified through the second-twist demonstration. Trek Pack 45 L was updated from 1.6 kg to 1.8 kg through one Admin API mutation. The product specifications, dynamic stat block and collection product card all displayed 1.8 kg without a theme code change.

A text setting can connect to a weight metafield, as well as a whole number or single line text metafield. A multi-line text metafield requires a rich text setting. The product template uses a section that supports blocks, allowing the connected stat block to be available as a dynamic source.

### Question 5 - GraphQL query cost

Each GraphQL operation is documented with its purpose, query-cost observations and relevant errors. The response's `extensions.cost` object provides `requestedQueryCost` and `actualQueryCost`. Requested cost is the estimated cost before execution; actual cost is the cost charged after execution.

Observed Admin API costs during this assignment include:

| Operation | Requested cost | Actual cost | Result |
|---|---:|---:|---|
| Product weight batch 1 | 70 | 70 | 15 metafields saved |
| Product weight batch 2 | 70 | 70 | 15 metafields saved after correction |
| Waterproof rating update | 22 | 22 | 3 metafields saved |
| Waterproof choices definition update | 11 | 11 | Definition updated |
| Invalid waterproof rating attempt | 14 | 14 | Rejected with `INVALID_VALUE` |
| Correct existing waterproof ratings | 19 | 19 | 2 metafields corrected |
| Final waterproof rating verification | 14 | 14 | 30 products inspected |
| Publish size chart metaobject | 11 | 11 | Status changed to ACTIVE |
| Link shared size chart to two products | 18 | 18 | 2 references saved |
| Verify size chart references | 8 | 8 | Both products reference the same entry |
| Missing-namespace test write | 14 | 14 | Test value written to app namespace |
| Delete missing-namespace test value | 10 | 10 | Test value removed |

The Storefront API exercise against `mock.shop` returned a requested cost of 21 points. The mock response did not provide an actual cost.

The deliberate negative-weight attempt returned no saved metafields and a `userErrors` entry stating that the value must be non-negative. Its failed response is also retained as evidence of atomic mutation behaviour.

### Question 6 - Thirty weights in atomic batches

The thirty product weights were sent using two `metafieldsSet` calls:

- Batch 1: 15 product weight metafields.
- Batch 2: the remaining 15 product weight metafields.

Each call used variables and explicitly specified the `custom` namespace, the `weight` key and the product owner ID. Both successful batches returned 15 metafields and an empty `userErrors` array. Each successful mutation had a requested and actual query cost of 70 points.

`metafieldsSet` is atomic: if one value in a batch is invalid, none of the metafields in that call are saved. The deliberate invalid value was the Trail Map weight of `-60 g`. Shopify rejected the entire batch, returning no metafields and a `userErrors` entry stating that the value must be non-negative. The other batch remained saved.

The invalid value was corrected to `60 g`, and the failed batch was successfully rerun. Final pagination verification confirmed all 30 products have weight metafields. Page one returned 20 products with no missing weights and `hasNextPage: true` (requested cost 12; actual cost 12). Page two returned 10 products with no missing weights and `hasNextPage: false` (requested cost 12; actual cost 7).

### Question 7 - Verifying API writes

An HTTP 200 response alone does not prove that a mutation succeeded. Each operation was checked using the top-level GraphQL `errors` array, the mutation's `userErrors` array, returned data and follow-up queries.

The following deliberate failure demonstrations were performed:

| Demonstration | Observed result | Cleanup or verification |
|---|---|---|
| Invalid waterproof rating (`Ultra waterproof`) | No metafields saved; `INVALID_VALUE` reported because the value was not in the permitted choices. | Existing valid product values were queried and preserved. |
| Misspelled GraphQL field (`productKind`) | GraphQL validation rejected the query because the field does not exist on `Product`. | No mutation or data change occurred. |
| Missing metafield namespace | The write succeeded in the app namespace `app--2315872`, rather than `custom`. | The misplaced value was found by inspecting product metafields and deleted successfully. |
| Missing Liquid empty-value checks | The storefront displayed blank Waterproof rating and Materials rows for Trail Map. | The original snippet was restored and pushed to the unpublished draft theme. |

The negative weight test also demonstrated atomic behaviour. A batch containing the invalid `-60 g` value returned no saved metafields. After correcting the value to `60 g`, the batch succeeded.

The `custom` namespace is explicitly included in the intended product metafield writes. This ensures the theme reads the same namespace in which the data is stored.

### Question 8 - Limits of automated checks

Theme Check can identify supported theme code, Liquid, schema and translation problems, but it cannot prove that product data is correct, that the merchant has configured every product, or that the product page looks intentional for every combination of missing specifications.

GraphiQL's editor validation can identify GraphQL syntax and schema errors, but it cannot prove that a mutation saved the intended metafield, that the namespace is correct, or that the storefront displays the result correctly.

Manual verification completed so far:

- Inspected the product metafield and Size chart metaobject definitions.
- Enabled Storefront API access for the relevant definitions.
- Enforced the four permitted waterproof-rating choices and verified all populated ratings across 30 products.
- Queried products and verified the corrected waterproof-rating values.
- Executed two successful 15-product weight batches and corrected the rejected negative weight from `-60 g` to `60 g`.
- Created and published a Size chart metaobject and linked it to two jacket products.
- Verified that both jacket products reference the same Size chart metaobject, then edited its M-size chest measurement once (101 cm to 102 cm) and confirmed the update on both product pages.
- Updated Trek Pack 45 L from 1.6 kg to 1.8 kg and verified the product page, dynamic stat block and collection product card.
- Captured the four deliberate failure demonstrations and restored the temporary changes.
- Tested the Storefront API query against mock.shop.

Remaining verification before submission:

- Run the final Theme Check and Git checks, then review the complete pull request diff.

### Assignment 13.3 API version and files

The Admin API version for this assignment is `2026-10`. GraphQL operations will be stored in `graphql/queries.graphql`, with reusable variable examples in `graphql/variables/`. A separate `graphql/storefront-mock-shop.graphql` file will contain the Storefront API exercise.

Real product IDs, metaobject IDs and access tokens will not be committed. Variable examples in Git will use placeholders.

---

### Assignment 13.3 - Two APIs

The **Admin API** and **Storefront API** both use GraphQL, but serve different purposes. The Admin API is used by apps and staff tools to manage store data, including products, metafields and metaobjects. It requires a private Admin API access token, which must be kept server-side and never exposed in browser code. During this assignment, the Admin API was accessed through the Shopify GraphiQL app using API version `2026-10`.

The Storefront API is designed for customer-facing storefronts. It provides access to published storefront data, such as products, collections and carts. A real Storefront API integration uses a Storefront access token, which can be exposed in a public storefront where appropriate. It can run in a browser or on a server. For this assignment, the query was tested against `https://mock.shop/api`, which required no account or token. The query returned five sample products and reported a requested cost of 21 points; the mock.shop response did not provide an actual query cost.

The Admin API has broader access according to its granted permissions and supports merchant data management. The Storefront API is intended for shopping experiences and does not provide the same administrative access or product-management write capabilities.
