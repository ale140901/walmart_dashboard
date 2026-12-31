# Portfolio Project: Walmart Data

## Data Structure
<li><bold>Source:</bold> https://www.kaggle.com/datasets/najir0123/walmart-10k-sales-datasets</li><br>

The dataset have the following columns:<br>
| Column | Definition |
| :--- | :--- |
| `invoice_id` | Unique identifier for each sales transaction. |
| `branch` | Specific Walmart store branch where the sale occurred (e.g., `WALM003`). |
| `city` | City where the store branch is located. |
| `category` | Product line or department of the item sold (e.g., Health and beauty, Electronic accessories). |
| `unit_price` | Price of a single unit of the product before quantity multiplication. |
| `quantity` | Number of units purchased in the transaction. |
| `date` | Date when the transaction took place. |
| `time` | Time of day when the transaction was completed. |
| `payment_method` | Payment method used by the customer (e.g., Ewallet, Cash, Credit card). |
| `rating` | Customer satisfaction rating for the shopping experience (scale of 1–10). |
| `profit_margin` | Profit margin percentage earned on the transaction. |

## Approach
<li>Data exploration and cleaning on BigQuery</li>
<li>The data rep will be on BigQuery, so the dashboard that will be made on DataStudio will not slow down</li>
<li>The data rep will be connected to DataStudio with view tables</li>

## BigQuery
The advantage of using BigQuery as a data source is that the dashboard will run faster and, in the future, it can be used to upload the database automatically, increasing the efficience of the decision-making process.

The whole process is on: [bigquery](bigquery)

## Dashboard: Using DataStudio
