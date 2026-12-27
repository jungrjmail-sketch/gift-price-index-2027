---
license: cc-by-4.0
pretty_name: GiftGPT.bot 2027 Gift Price Index
size_categories:
  - n<1K
task_categories:
  - tabular-classification
  - tabular-regression
tags:
  - gifts
  - pricing
  - ecommerce
  - benchmark
  - giftgpt
---

# GiftGPT.bot 2027 Gift Price Index

[![GiftGPT.bot Badge](https://giftgpt.bot/api/badge?brand=Fellow)](https://giftgpt.bot/compare/)

Open **CC-BY 4.0** reference dataset of **114 curated gifts** across **10 categories** published by [GiftGPT.bot](https://giftgpt.bot/) (part of the [2Space Open Web Benchmarks](https://giftgpt.bot/compare/)).

- **Live Comparison & Methodology:** [https://giftgpt.bot/compare/](https://giftgpt.bot/compare/)
- **Interactive Gift Badges:** [https://giftgpt.bot/badges/](https://giftgpt.bot/badges/)
- **Machine-Readable Index:** [https://giftgpt.bot/llms.txt](https://giftgpt.bot/llms.txt)

## Summary Statistics

- **Records:** `114` curated products (`gift-price-index-2027.csv`, 50,492 bytes)
- **Categories (10):** `outdoors-travel`, `home-living`, `games-hobbies`, `handmade-personalized`, `wellness-selfcare`, `tech-gadgets`, `books-learning`, `food-coffee`, `fashion-accessories`, `experiences`
- **Price Range (USD):** `$14.00` min · `$49.00` median · `$86.42` mean · `$650.00` max
- **Zero-Clutter / Consumable Picks:** `23` (`3` digital delivery)
- **Retailers Covered:** `Amazon`, `Temu`, `eBay`

## Columns

`id`, `title`, `category`, `price_usd`, `budget_tier`, `delivery_type`, `is_zero_clutter_or_consumable`, `merchant`, `network`, `occasions`, `rating`, `review_count`, `product_url`

## Note on Affiliate Links

`product_url` values in the source CSV include `giftgpt.bot` attribution parameters (`amazon`, `temu`, `ebay`) as originally published in the live GiftGPT.bot public dataset.

## Citation

See [`CITATION.cff`](CITATION.cff). Licensed under **CC-BY 4.0** — attribute **2Space / GiftGPT.bot ([https://giftgpt.bot/compare/](https://giftgpt.bot/compare/))**.

- **Downloadable CSV:** [https://giftgpt.bot/data/gift-price-index-2027.csv](https://giftgpt.bot/data/gift-price-index-2027.csv)
