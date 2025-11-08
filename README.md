# 📦 FedEx Shipment Data Analysis

This project explores and cleans FedEx shipment data to gain insights into shipping modes, costs, delivery dates, and insurance coverage. It demonstrates effective data wrangling, handling missing values, and working with real-world logistics datasets using Python and pandas.

---

## 📁 Project Structure

```
fedex-shipment-analysis/
├── data/
│   └── fedex_dataset.csv
├── notebooks/
│   └── FedEx_Analysis.ipynb
├── fedex_cleaning.py
├── README.md
└── requirements.txt
```

---

## 🔍 Project Objectives

- Load and inspect the FedEx shipment dataset
- Clean and preprocess data:
  - Handle missing values
  - Fix incorrect datatypes
  - Remove duplicates
- Analyze key metrics:
  - Most used shipment modes
  - Distribution of shipment insurance values
  - Shipment date consistency
- Prepare the data for further modeling or visualization

---

## 🛠 Technologies Used

- Python 3.x
- pandas
- NumPy
- Jupyter Notebook
- matplotlib / seaborn (optional for visualization)

---

## ⚙️ Installation

1. Clone the repository:
```bash
git clone https://github.com/yourusername/fedex-shipment-analysis.git
cd fedex-shipment-analysis
```

2. Create a virtual environment and install dependencies:
```bash
pip install -r requirements.txt
```

3. Launch the notebook (optional):
```bash
jupyter notebook notebooks/FedEx_Analysis.ipynb
```

---

## 📊 Example Insights

- The most frequent shipment mode is **Standard Class**.
- Many records have missing insurance values, which are imputed with `0`.
- Shipment dates are inconsistent and require conversion to proper `datetime` format.
- Duplicate records are removed to ensure clean analysis.

---

## ⚠️ Warnings Handling

Warnings like `SettingWithCopyWarning` and `FutureWarning` have been suppressed using:

```python
import warnings
warnings.filterwarnings('ignore')
```

This ensures smooth execution during data cleaning.

---

## 📌 Future Improvements

- Add visualizations using `seaborn` or `plotly`
- Perform predictive modeling (e.g., cost estimation)
- Automate report generation

---


---



---



