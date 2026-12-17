# Live transfer: changes from 2026-12-11 (updated 2026-12-17)

Source commit: `0658ee6` ("updated"), plus the Pricing Policy popup updates from 2026-12-13 (`ae3ec94`) and 2026-12-17 (not yet committed). The earlier commit `94f54ad` is only the initial theme import, so it is not part of this transfer.

Three features were added:

1. **Price colours**: regular, sale and compare-at price colours can now be set in Theme settings. The hard-coded red is gone.
2. **Sale badge colours**: the sale badge now uses its own background and text colour pickers. The old colour-scheme dropdown is gone. The badge corner radius is adjustable in 1px steps.
3. **Pricing Policy ("Comp value") popup**: on the product page, a "Comp value ⓘ" link appears under the compare-at price. Clicking it opens a popup with the pricing policy text. It only shows when the product has a compare-at price above its price.

The product page price layout was also restyled: big price, then the compare-at price with "Comp value" under it, then the Sale badge.

### Update 2026-12-13: Pricing Policy popup

- **New "Popup subheading" setting**: a text field under "Popup heading". It shows directly below the heading and is hidden when left blank. The default is **"Comparable Value"**.
- **Alignment now applies to the content only**: renamed **"Content alignment"**. Left, center and right move the popup content only. The heading and subheading always stay left-aligned.
- **Heading and subheading share one style**: both are 16px, bold, line height 25px, navy `#0E1B4D`, with **32px** of space below each.
- The bold "Comparable Value" line was removed from the default **Popup content**, because it now comes from the subheading field.

### Update 2026-12-17: Pricing Policy defaults and Justify

- **Enable Pricing Policy is now ON by default** (it was OFF).
- **Content alignment has a fourth option, Justify**: the options are now Left, Center, Right and Justify, and the default is **Justify** (it was Left). It still applies to the popup content only.
- The setting type changed from `text_alignment` to `select`, because Shopify's `text_alignment` only supports left, center and right. The setting ID (`pricing_policy_alignment`) is the same, so a saved left/center/right value still works.
- Files changed: `config/settings_schema.json`, `locales/en.default.schema.json`, `assets/component-price.css`, `sections/main-product.liquid`.

> New defaults only apply where no value has been saved yet. If the live theme already has Pricing Policy saved as OFF or the alignment saved as Left, change it by hand in the customizer.

---

## 1. Files to copy to the live theme

Copy each file **whole**. Every change in them is from this transfer.

| File | What changed |
|---|---|
| `assets/component-price.css` | Appended: Comp value button styles + Pricing Policy popup styles (overlay, 732px card, animation). Heading and subheading share one rule (16px / bold / 32px bottom space) and always stay left; the alignment rules (`.pricing-policy-modal__content--left/center/right/justify`) apply to the content only |
| `assets/custom.css` | Removed the hard-coded `color: red` on prices (around line 1072). Appended the new price colour, price layout, sale badge, sold-out badge and comp-value layout rules |
| `config/settings_schema.json` | New "Price color" group under Colors; sale badge background/text pickers; new **Pricing Policy** settings group (enable, default ON; heading; **subheading**, default "Comparable Value"; content; content alignment select, default Justify); badge radius step 2 → 1 (default 5) |
| `layout/theme.liquid` | New CSS variables: `--sale-badge-background`, `--sale-badge-text`, `--color-price-regular`, `--color-price-sale`, `--color-price-compare` |
| `layout/password.liquid` | New CSS variables: `--sale-badge-background`, `--sale-badge-text` |
| `sections/main-product.liquid` | Liquid at the top decides whether to show the Pricing Policy; the price block gets the `price-block` class and passes `pricing_policy_modal`; the popup `<modal-dialog>` is added after the other popups, with the heading `<h2>`, then the subheading `<p class="pricing-policy-modal__subheading">` (only when set), then the content `<div class="rte pricing-policy-modal__content--{alignment}">` |
| `snippets/price.liquid` | New optional `pricing_policy_modal` parameter; compare-at price now wrapped in `div.price__compare` with the Comp value button; `price--has-comp-value` class; sale badge uses `badge--sale` |
| `snippets/card-product.liquid` | Both sale badges (2 places) now use `badge--sale` instead of `color-{{ settings.sale_badge_color_scheme }}` |
| `locales/en.default.schema.json` | Labels for all the new settings, including "Popup subheading", "Content alignment" and its four options |
| `locales/*.json` (31 storefront locale files) | Added two keys under `products.product.price`: `comp_value` and `pricing_policy` |

Storefront locale files, all with the same two-key addition:
`bg-BG, cs, da, de, el, en.default, es, fi, fr, hr-HR, hu, id, it, ja, ko, lt-LT, nb, nl, pl, pt-BR, pt-PT, ro-RO, ru, sk-SK, sl-SI, sv, th, tr, vi, zh-CN, zh-TW`

> If the live theme has its own translation edits, don't overwrite its locale files. Add only these two keys inside `products.product.price` in each one, for example in `en.default.json`:
> ```json
> "comp_value": "Comp value",
> "pricing_policy": "Pricing Policy"
> ```

### ⚠️ Do NOT copy `config/settings_data.json`

That file holds the live store's customizer values (colours, logos, links and so on). Overwriting it would reset the live store. Set the values by hand in the customizer instead (step 3).

---

## 2. Upload order (to avoid errors)

1. `locales/en.default.schema.json`, then `locales/*.json` (the translation keys must exist before the schema and liquid that use them)
2. `config/settings_schema.json`
3. `assets/component-price.css`, `assets/custom.css`
4. `layout/theme.liquid`, `layout/password.liquid`
5. `snippets/price.liquid`, `snippets/card-product.liquid`
6. `sections/main-product.liquid`

Shopify CLI option (push only these files to the live theme):

```bash
shopify theme push --theme <LIVE_THEME_ID> \
  --only assets/component-price.css --only assets/custom.css \
  --only config/settings_schema.json \
  --only layout/theme.liquid --only layout/password.liquid \
  --only sections/main-product.liquid \
  --only snippets/price.liquid --only snippets/card-product.liquid \
  --only "locales/*.json"
```

> Back up the live theme first: **Online Store → Themes → … → Duplicate**.

---

## 3. Customizer settings on live (Theme settings)

| Location | Setting | Value used on dev |
|---|---|---|
| Colors → Price color | Regular price | `#FF0000` (default) |
| Colors → Price color | Sale price | `#FF0000` (default) |
| Colors → Price color | Compare-at price | `#686868` (default) |
| Badges | Corner radius | `5px` |
| Badges | Sale badge background | `#EB001B` (default) |
| Badges | Sale badge text | `#FFFFFF` (default) |
| **Pricing Policy** | Enable Pricing Policy | ✅ **ON** (default) |
| Pricing Policy | Popup heading | leave blank, so the translated "Pricing Policy" text is used |
| Pricing Policy | **Popup subheading** | `Comparable Value` (default) |
| Pricing Policy | Popup content | default "Comp value represents…" text, or the client's text |
| Pricing Policy | **Content alignment** | `Justify` (default) |

Click **Save**.

> ⚠️ If the live **Popup content** was already saved with the bold "Comparable Value" line at the top, "Comparable Value" will show twice. Delete that line from Popup content, then click **Save**.

---

## 4. Checklist after going live

- [ ] Product **with** a compare-at price: big sale price, crossed-out compare-at price on the right, "Comp value ⓘ" under it, and the Sale badge
- [ ] Clicking "Comp value" opens the popup (dark overlay, white card); the X and clicking outside both close it; the page doesn't jump sideways
- [ ] The popup shows the heading, then the "Comparable Value" subheading, then the content; "Comparable Value" doesn't show twice
- [ ] Heading and subheading are both 16px and bold, with 32px of space below each
- [ ] Clearing the subheading hides it completely (no empty gap)
- [ ] On a fresh setup, Pricing Policy is ON and Content alignment is Justify
- [ ] Content alignment shows four options (Left, Center, Right, Justify); each one changes only the content; the heading and subheading stay left
- [ ] Product **without** a compare-at price: no Comp value link, and the price uses the "Regular price" colour
- [ ] Product with variants: switching variants updates the price and the Comp value link correctly
- [ ] Sold-out product shows the Sold out badge
- [ ] Collection and home product cards: the Sale badge uses the new colours; the price colour is correct
- [ ] Check on mobile (< 750px): the popup and price layout look right
- [ ] Switch to another language: "Comp value" and "Pricing Policy" are translated
- [ ] Changing the price colour or badge colour in the customizer updates the storefront

---

## 5. Rollback

Restore from the backup made in step 2 (Themes → publish the duplicate), or re-upload the old versions of the files listed in section 1.
