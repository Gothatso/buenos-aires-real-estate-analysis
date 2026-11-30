# Buenos Aires Apartment Price Prediction 🏙️

Can we predict apartment prices in Buenos Aires from size, type, and location?

I built this while completing a short course at **WorldQuant University**.
This project uses supervised machine learning (linear regression) to answer that question.

## Project parts

| Part | Topic | Status |
|------|-------|--------|
| 1 | Data loading, cleaning, and feature engineering | ✅ Done |
| 2 | Baseline model and linear regression | Coming soon |
| 3 | Ridge and Lasso (regularization) | Coming soon |
| 4 | Comparing models and picking the best | Coming soon |

## Part 1: Data Loading, Cleaning, and Feature Engineering

Machine learning needs clean, number-based data. In this part I prepared the data step by step.

| Step | What I did | Why |
|------|------------|-----|
| Load files | Used `glob` to find and merge 5 CSV files (43029 rows) | One dataset without typing each file name |
| Filter | Kept apartments in Capital Federal under $400,000 | One kind of market gives clearer patterns |
| Outliers | Kept the 10th to 90th percentile of surface area | Extreme sizes can distort a linear model |
| New columns | Split text into `lat`, `lon`, and `neighborhood` | Models need numbers and clear categories |
| Missing values | Dropped columns that are more than 50% empty | Filling most of a column would invent data |
| Redundant columns | Dropped `surface_total_in_m2` | It repeats `surface_covered_in_m2` |
| Data leakage | Dropped columns built from the price | The model must not "see" the answer |
| One function | Built `clean_files()` with `.pipe()` | Every part starts from the same clean data (6247 rows left) |
| Train-test split | 80% train (4997 rows), 20% test (1250 rows), `random_state=42` | Test on apartments the model has not seen |

### What I learned
- How to load many files at once with `glob`
- Filtering with `.loc[]` and `.query()`
- Removing outliers using quantiles
- Splitting text columns into new columns
- Reading missing-value charts and a correlation heatmap
- What multicollinearity and data leakage are, and why they hurt a model
- Why one-hot encoding is better than giving each category a number
- Why a model is tested on data it has never seen (generalization and overfitting)
- Building a cleaning pipeline with `.pipe()`

## Tools used
Python, pandas, NumPy, Matplotlib, Seaborn, missingno, scikit-learn, Jupyter Notebook

## How to run this project
1. Clone the repository
   ```bash
   git clone https://github.com/Gothatso/buenos-aires-real-estate-analysis.git
   cd buenos-aires-real-estate-analysis
   ```
2. Create and activate a virtual environment
   ```bash
   python -m venv venv
   venv\Scripts\activate        # Windows
   source venv/bin/activate     # Mac/Linux
   ```
3. Install the libraries
   ```bash
   pip install -r requirements.txt
   ```
4. Add the data files `buenos-aires-real-estate-1.csv` to `-5.csv` to the `data/` folder
   (provided in the WorldQuant University course)
5. Open `01_data_loading_cleaning_and_feature_engineering.ipynb` and click **Run All**

## Project structure