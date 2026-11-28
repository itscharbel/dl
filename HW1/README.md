# HW1 – Data Pre-processing on Telecom Customer Data

Lab 1 of the Neural Networks & Deep Learning lab. The goal is to turn two raw telecom exports into one clean,
model-ready table (one row per customer, no missing values) for churn prediction.

## Files

| File | Description |
|---|---|
| `DL_HW1_worked_example.ipynb` | The full worked solution (EDA, cleaning, integration, transformation, reduction) |
| `customers.csv` | Raw CRM export, 1225 rows × 9 columns |
| `monthly_usage.csv` | Raw monthly network usage, 6689 rows × 9 columns |
| `customers_clean.csv` | **Output** of the notebook, 1200 rows × 25 columns |

## Dataset

Synthetic data for a telecom operator with customers in DR Congo (Kinshasa, Lubumbashi, Goma, Kisangani)
and Ethiopia (Addis Ababa, Gondar, Bahir Dar, Hawassa). Usage covers January–June 2026.
The target is `churn` (about 14% Yes).

**`customers.csv`** – one row per customer

| Column | Meaning |
|---|---|
| `customer_id` | ID such as `CUST-00052` |
| `gender`, `date_of_birth`, `city` | Demographics |
| `contract_type` | Prepaid or Postpaid |
| `tenure_months` | Months as a customer |
| `monthly_charge_usd` | Monthly bill in USD |
| `num_complaints` | Number of complaints |
| `churn` | Target: did the customer leave (Yes/No) |

**`monthly_usage.csv`** – up to 6 rows per customer

| Column | Meaning |
|---|---|
| `cust_no` | Customer number (the integer part of `customer_id`) |
| `month` | Month, `YYYY-MM` |
| `minutes_day`, `minutes_evening`, `minutes_night`, `total_minutes` | Call minutes |
| `sms_count` | SMS sent |
| `data_volume`, `data_unit` | Data used, in MB or GB (mixed) |

**Known problems in the raw data** (all handled in the notebook): duplicates, inconsistent spellings
(gender, city, contract type), missing values, impossible values (negative tenure, `9999` charge placeholder,
impossible ages, invalid data volumes), mixed MB/GB units, and different ID formats between the two files.

## Run

Works in Google Colab (reads from Drive) or locally (reads from this folder):

```bash
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook DL_HW1_worked_example.ipynb
```

Running the last cell writes `customers_clean.csv`.
