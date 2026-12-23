# Olist Dataset Inventory

## Source

Brazilian E-Commerce Public Dataset by Olist.

Source: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

## Dataset Overview

The nine files in `datasets/olist/source/` form the M1 batch. Sizes are measured in bytes so the local total can be compared directly with S3.

| File | Local size (bytes) |
|---|---:|
| olist_customers_dataset.csv | 9,033,957 |
| olist_geolocation_dataset.csv | 61,273,883 |
| olist_order_items_dataset.csv | 15,438,671 |
| olist_order_payments_dataset.csv | 5,777,138 |
| olist_order_reviews_dataset.csv | 14,451,670 |
| olist_orders_dataset.csv | 17,654,914 |
| olist_products_dataset.csv | 2,379,446 |
| olist_sellers_dataset.csv | 174,703 |
| product_category_name_translation.csv | 2,613 |
| **Total** | **126,186,995** |

## Initial Observations

- The dataset contains multiple related business domains.
- File sizes vary considerably.
- Geolocation represents the largest source file.
- The dataset is suitable for practicing batch ingestion and subsequent analytical processing.

## M1 Ingestion Status

All nine CSVs were uploaded unchanged to `raw/olist/source/`. The recorded S3 count and total size match this inventory after excluding the zero-byte folder marker. The [ingestion results](../architecture/m1-ingestion-results.md) also document a SHA-256 match for `olist_orders_dataset.csv`.

Keep the raw dataset files out of GitHub.
