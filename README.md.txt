# Credit Card Fraud Detection

A Python project demonstrating credit card fraud detection using a Random Forest Classifier.  
The project can generate a **fake dataset** automatically if no CSV is provided, and also allows using a real dataset.

---

## Features

- Automatically generates a **fake dataset** if `data/credit.csv` is missing.  
- Accepts a **real dataset** if the user places `credit.csv` in the `data/` folder.  
- Displays dataset summary statistics, correlation heatmap, and trains a Random Forest classifier.  
- Visualizes the results for better understanding.

---

## Dataset Columns

| Column  | Description |
|---------|-------------|
| `Time`  | Seconds elapsed since the first transaction. |
| `V1`–`V10` | Anonymized PCA features derived from transaction data. |
| `Amount` | Transaction amount in USD. |
| `Class` | 0 = valid, 1 = fraud. |

---

## How to Run

1. Make sure you have Python installed.  
2. Install required packages:  

```bash
pip install -r requirements.txt

