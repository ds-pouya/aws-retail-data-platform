# Olist Dataset Inventory

## Source

Brazilian E-Commerce Public Dataset by Olist.

Source: https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce

## Dataset Overview

The dataset contains nine CSV files representing different e-commerce business domains.

| File | Approximate Size |
|---|---:|
| olist_customers_dataset.csv | 8.6 MB |
| olist_geolocation_dataset.csv | 58 MB |
| olist_order_items_dataset.csv | 15 MB |
| olist_order_payments_dataset.csv | 5.5 MB |
| olist_order_reviews_dataset.csv | 14 MB |
| olist_orders_dataset.csv | 17 MB |
| olist_products_dataset.csv | 2.3 MB |
| olist_sellers_dataset.csv | 171 KB |
| product_category_name_translation.csv | 2.6 KB |
| **Total** | **Approximately 121 MB** |

## Initial Observations

- The dataset contains multiple related business domains.
- File sizes vary considerably.
- Geolocation represents the largest source file.
- The dataset is suitable for practicing batch ingestion and subsequent analytical processing.

## Ingestion Considerations

- Preserve original CSV files.
- Avoid modifying source data during ingestion.
- Verify successful uploads.
- Record source file sizes for comparison with uploaded objects.
- Do not commit raw dataset files to GitHub.