# Fixing Shopify and WooCommerce Product CSVs: A Pre-Import Checklist

By Digitrove (getdigitrove). Product CSV imports usually fail for boring, fixable reasons. Run this checklist on a copy of your file before uploading.

## 1. Headers must match exactly
Use the platform's current template. Do not rename, reorder casually, or add extra columns. Shopify expects fields such as Handle, Title, and Variant SKU; WooCommerce expects fields such as Type, SKU, and Name.

## 2. One row per variant, grouped correctly
Variants of one product share the same Handle (Shopify) or parent reference (WooCommerce). Blank handle rows in the middle break grouping and create duplicate products.

## 3. SKUs are unique and stable
No duplicates, no leading/trailing spaces, and never let Excel turn SKUs like 00123 into 123. Format the SKU column as Text before pasting.

## 4. Prices are plain numbers
Use 19.99, not $19.99 or 19,99. Remove currency symbols, thousands commas, and text like 'from'.

## 5. Image URLs are public and direct
Each image link must open without a login and point to the image file itself. Test three random URLs in a private browser window.

## 6. Encoding and delimiters
Save as UTF-8 CSV. Watch for semicolon-delimited files from European Excel locales, smart quotes in titles, and line breaks inside descriptions that split one product into two rows.

## 7. Test with five products first
Import a small sample, check titles, prices, variants, and images in the store, then import the full file. Keep the original export untouched as your backup.

## Seller disclosure
I run Digitrove and sell a related tool: Product CSV Rescue ($29) at https://getdigitrove.gumroad.com/l/product-csv-rescue . Store: https://getdigitrove.gumroad.com . This checklist is free to use whether or not you buy anything.
