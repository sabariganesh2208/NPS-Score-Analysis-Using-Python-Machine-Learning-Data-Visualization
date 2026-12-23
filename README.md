# NPS Score Analysis Using Python, Machine Learning & Data Visualization

## Project Overview

This project analyzes customer Net Promoter Score (NPS) ratings to understand customer satisfaction across products and regions. It uses Python for data cleaning, exploratory data analysis (EDA), visualization, NPS calculation, and a Random Forest classification model to identify customers who may be detractors.

The project is intended to help businesses identify dissatisfaction patterns and prioritize customer experience improvements.

## Objectives

- Explore customer ratings and feedback.
- Classify customers as Promoters, Passives, or Detractors.
- Calculate the overall NPS.
- Compare NPS across regions and products.
- Identify regions with a high percentage of detractors.
- Review feedback from customers who gave low scores.
- Train a machine learning model to predict potential detractor customers.

## Technologies and Libraries

- Python
- Jupyter Notebook
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn

## Dataset

The notebook is designed to use an Excel dataset containing customer-level NPS information. The columns used in the analysis include:

| Column | Description |
|---|---|
| `score` | Customer rating from 0 to 10 |
| `age` | Customer age |
| `gender` | Customer gender |
| `region` | Customer region |
| `product` | Product associated with the feedback |
| `feedback` | Customer feedback or complaint text |

**Note:** The notebook currently reads an Excel file from a local Windows path. Update the path in the data-loading cell to the location of your own dataset before running the notebook. Do not commit private or confidential customer data to a public GitHub repository.

Example:

```python
df = pd.read_excel("data/nps_customer_data.xlsx")
```

## NPS Methodology

Customers are grouped according to their rating:

| Customer category | Rating |
|---|---:|
| Promoter | 9–10 |
| Passive | 7–8 |
| Detractor | 0–6 |

The Net Promoter Score is calculated as:

```text
NPS = Promoter Percentage - Detractor Percentage
```

The NPS ranges from **-100 to +100**.

## Project Workflow

1. **Import libraries** – Load the Python and machine learning libraries.
2. **Load the dataset** – Read customer NPS data from an Excel file.
3. **Explore the data** – Inspect sample records, data types, summary statistics, missing values, and duplicates.
4. **Clean the data** – Remove duplicate records and retain ratings between 0 and 10.
5. **Create NPS categories** – Label each customer as Promoter, Passive, or Detractor.
6. **Calculate NPS** – Calculate promoter, passive, and detractor percentages and the overall NPS.
7. **Visualize customer satisfaction** – Plot rating distribution, NPS category distribution, regional NPS, and product-wise ratings.
8. **Build a machine learning model** – Create a binary target for detractor identification and train a Random Forest classifier.
9. **Evaluate the model** – Review accuracy, precision, recall, F1-score, classification report, and confusion matrix.
10. **Generate business insights** – Compare product and regional performance and examine feedback from detractors.

## Visualizations

The notebook includes:

- Customer rating distribution
- NPS category distribution
- NPS score by region
- Product-wise customer rating box plot
- Random Forest confusion matrix
- Product-wise NPS comparison

## Machine Learning Approach

The model predicts whether a customer is a detractor.

- **Target:** `1` for a detractor (score 0–6); `0` otherwise.
- **Input features:** `age`, `gender`, `region`, and `product`.
- **Numerical preprocessing:** Missing age values are imputed using the median.
- **Categorical preprocessing:** Missing categorical values are imputed using the most frequent value, then one-hot encoded.
- **Classifier:** Random Forest Classifier.
- **Validation:** 80% training data and 20% test data, using a stratified split.

The notebook reports:

- Accuracy
- Precision
- Recall
- F1-score
- Classification report
- Confusion matrix

Model metrics should be interpreted together, particularly recall and F1-score, because identifying detractors is an important project objective.

## Business Questions Addressed

- What percentage of customers are detractors?
- Which product has the lowest NPS?
- Which region has the highest detractor percentage?
- What feedback is most common among customers who gave a score of 6 or below?
- Can customer age, gender, region, and product information help identify potential detractors?

## Business Recommendations

Based on the analysis, businesses can consider:

- Investigating products with consistently low NPS.
- Reviewing customer experience in regions with high detractor percentages.
- Contacting dissatisfied customers to understand their concerns.
- Improving customer support and complaint resolution.
- Monitoring NPS regularly to identify changes in customer satisfaction.

These are recommendations to investigate; actual business decisions should be based on the results produced by the dataset.

## Installation

Install the required libraries:

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl jupyter
```

## How to Run

1. Clone or download this repository.
2. Install the dependencies listed above.
3. Place your Excel dataset in the project folder (or update the file path in the notebook).
4. Open Jupyter Notebook.
5. Open the NPS project notebook.
6. Run the cells from top to bottom.

## Repository Structure

```text
NPS-Score-Analysis/
│
├── NPS_PROJECT.ipynb
├── data/
│   └── nps_customer_data.xlsx   # Optional; do not upload private data
├── README.md
└── requirements.txt             # Optional
```

## Limitations and Future Improvements

- Add a detailed missing-value treatment strategy and validate data quality before analysis.
- Compare the Random Forest model with Logistic Regression and other classifiers.
- Tune model hyperparameters using cross-validation.
- Add ROC-AUC and precision-recall analysis where appropriate.
- Review feature importance and explain model predictions.
- Add text analysis or NLP to categorize customer feedback.
- Track NPS over time if reliable date information is available.

## Author

**SABARI GANESH**

Data Science Project | Python | Machine Learning | Customer Analytics

---

*This project is for learning and portfolio demonstration. Results depend on the dataset supplied when the notebook is run.*
