# NavoriDataFeed

A generic XML data feed for Navori digital signage templates (DEMO). Use it to drive promo slides, price lists and price-grid rows for any client: swap the placeholder text, prices and images for the client's own content, and the template updates on screen.

## Feed URL

Point the Navori data feed (XML) at:

```
https://sakeesh15.github.io/NavoriDataFeed/datafeed.xml
```

## How the feed is laid out

The feed is a list of `<item>` records inside `<items>`. Every record carries the same set of fields so Navori Datagrid columns stay consistent; fields a record doesn't use are left empty.

| Records | `record_type` | Use |
|---|---|---|
| 1-4 | `promo` | Full-screen or zone promo slides (featured product, sale, rewards, announcement) |
| 5 | `menu` | One price list / menu board, using the `menu_*` fields |
| 6-9 | `price_row` | Single-item price rows (Datagrid rows 6-9; row 9 is a promotion placeholder) |
| 10-13 | `price_row` | Bundle price rows (Datagrid rows 10-13; row 13 is a promotion placeholder) |

Add or remove records as needed; keep `sort_order` in sequence.

## Field reference

### Common fields (all records)

| Field | Purpose | Example |
|---|---|---|
| `record_type` | `promo`, `menu` or `price_row` | `promo` |
| `id` | Unique record ID | `REC01` |
| `sort_order` | Display order | `1` |
| `active` | `true` to show, `false` to hide | `true` |
| `category` | Grouping label | `Sale` |
| `title` | Main title | `Seasonal Sale` |
| `subtitle` | Secondary line | `Limited time only` |
| `headline` | Long headline / ticker text | `Seasonal Sale - Save up to 30%` |
| `headline_short` | Short, all-caps headline | `SAVE UP TO 30%` |
| `body` | Supporting copy | `Select items are on sale...` |
| `price` | Price or offer | `$49.99`, `30% OFF` |
| `price_note` | Text after the price | `each` |
| `original_price` | Was-price for strike-through | `$59.99` |
| `badge` | Corner badge | `NEW`, `SALE` |
| `cta` | Call to action | `SHOP NOW` |
| `image` | Main image URL (PNG/JPG) | |
| `logo` | Logo image URL | |
| `background_color` | Hex colour | `#FFFFFF` |
| `accent_color` | Hex colour | `#0057B8` |
| `website` | Web address | `www.yourbrand.com` |
| `footer_left` / `footer_center` / `footer_right` | Footer text | |
| `disclaimer` | Fine print | |
| `language` | `EN`, `FR`, ... | `EN` |
| `valid_from` / `valid_to` | Run dates (YYYY-MM-DD) | `2026-12-11` |

### Menu fields (`record_type` = `menu`)

| Field | Purpose |
|---|---|
| `menu_title` / `menu_subtitle` | Menu heading |
| `menu_section1_label` / `menu_section2_label` | Section headings (e.g. SINGLES, BUNDLES) |
| `menu_a1_name` ... `menu_a4_name` (+ `_price`, `_desc`) | Section 1 items |
| `menu_b1_name` ... `menu_b4_name` (+ `_price`, `_desc`) | Section 2 items |
| `menu_note` | Fine print under the menu |

## Images

The demo images are placeholders from placehold.co. Replace them with the client's artwork: upload the PNG/JPG to this repo and use `https://sakeesh15.github.io/NavoriDataFeed/<filename>` in the `image` or `logo` field. Suggested sizes: promo 600x400, price row 170x95, portrait menu 1080x1920.

## Legacy OLG demo

`OLGfeed_v3.xml` and the OLG / MenuLogo images are the original OLG demo. They are kept unchanged so existing Navori templates that point at them keep working.
