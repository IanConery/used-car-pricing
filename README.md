# Used Car Pricing Analysis

An end-to-end CRISP-DM analysis of what drives used car listing prices in the United States, built to give used car dealerships clear, data-backed guidance on inventory sourcing and pricing.

**Full Analysis Notebook:** [used_car_pricing.ipynb](used_car_pricing.ipynb)

---

## Project Overview

Starting from a Kaggle dataset of **426,880** U.S. used vehicle listings (`data/vehicles.csv`), we explored data quality issues, removed cross-posted duplicate listings and non-retail outliers, engineered age and annual-mileage features, and trained seven cross-validated regression models to predict listing `price` and quantify how individual vehicle attributes affect resale value.

After deduplicating repeated `VIN`s and cross-posted ads (a single vehicle appeared up to 261 times across regions) and scoping to mainstream retail inventory ($1,000 to $100,000, model years 1990 to 2022, 100 to 300,000 miles), our final modeling dataset contains **195,394 unique vehicles**.

---

## Key Findings

- **Age and mileage are the strongest depreciation drivers:** Holding other specs constant, each additional year of vehicle age reduces listing price by roughly **$900**, and each additional 10,000 miles reduces price by roughly **$710**. Value drops most steeply in the first 5 to 8 years and as vehicles cross the 50,000-mile and 100,000-mile marks.
- **Pickups, trucks, larger engines, and diesel hold value far longer than sedans:** Controlling for age and mileage, diesel vehicles command roughly **+$13,300** over gas models, pickups average **+$5,700** over sedans, and 8-cylinder engines average **+$5,200** over 4-cylinder engines. A 10-year-old pickup or truck still sells for a median near $20,000, outpricing a 5-year-old sedan ($17,000).
- **4WD holds a durable premium across every mileage tier:** Four-wheel-drive vehicles command roughly **+$5,000** over comparable front-wheel-drive vehicles, and that gap stays strong even past 100,000 miles ($13,000 median for 4WD vs. $7,000 for FWD in the 100K to 150K mile bracket).
- **Clean titles protect resale value:** Salvage and rebuilt titles carry roughly a **$4,700** discount compared to otherwise similar clean-title vehicles.
- **Brand positioning matters, especially among EVs:** Premium brands (such as Porsche, Tesla, and Land Rover) hold much higher values than economy makes (such as Fiat, Mitsubishi, Kia, and Hyundai) at comparable age and mileage. Within electric vehicles, Tesla commands a strong premium while older, shorter-range non-Tesla EVs depreciate steeply.
- **Paint color barely moves the needle:** Once age, mileage, make, drivetrain, and body style are known, exterior paint color has almost no effect on price.

![Median Resale Price by Vehicle Age, Segment, Mileage Tier, and Drivetrain](images/dealer_inventory_insights.png)

![Drop-Column Feature Importance and Ridge Attribute Premiums](images/feature_importance_and_premiums.png)

---

## Model Performance Summary

All models were evaluated with 5-fold cross-validation (`GridSearchCV`) using **RMSE** (in USD) as the primary selection metric, alongside **MAE** and **$R^2$** on a 20% held-out test set.

| Model | 5-Fold CV RMSE | Test RMSE | Test MAE | Test $R^2$ |
| --- | ---: | ---: | ---: | ---: |
| **Interaction Poly Ridge** | **$5,609** | **$5,643** | **$3,584** | **0.810** |
| Log-Target Poly Ridge | $6,832 | $6,815 | $4,033 | 0.723 |
| Numeric Poly Ridge | $6,841 | $6,880 | $4,634 | 0.717 |
| Lasso Regression | $7,343 | $7,349 | $5,042 | 0.677 |
| Ridge Regression | $7,339 | $7,355 | $5,044 | 0.677 |
| Linear Regression | $7,339 | $7,356 | $5,044 | 0.677 |
| Huber Regression | $7,556 | $7,519 | $4,932 | 0.662 |

- Expanding numeric and one-hot categorical features into degree-2 polynomial and pairwise interaction terms with Ridge regularization (`alpha = 50`) lifts test $R^2$ from **0.677 to 0.810**, capturing how depreciation curves differ across makes, drivetrains, fuel types, and body styles.
- Across mainstream vehicles under $35,000 (nearly 92% of the market), average absolute error stays between **$2,511** ($1K to $10K) and **$4,405** ($20K to $35K). Larger errors occur above $50,000 where exact model and trim packages drive wide price differences.

![Model Comparison Across Test RMSE, Test MAE, and Test R^2](images/model_comparison.png)

---

## Recommendations for Dealerships

- **Prioritize clean-title 4WD pickups, trucks, and diesel inventory:** These segments hold resale value best across both age and mileage.
- **Watch the 50K and 100K mileage milestones when buying:** Avoid paying near-low-mileage wholesale prices for vehicles about to cross a major odometer cutoff.
- **Be selective on branded titles and older compact EVs:** Only acquire salvage or rebuilt vehicles when the purchase discount comfortably exceeds the ~$4,700 retail penalty, and price older non-Tesla electric compacts conservatively.
- **Do not overpay for exterior color:** Treat paint color as a tie-breaker and put acquisition budget toward newer model years, lower mileage, 4WD, and clean titles.
- **Apply trim-level manual review above $50,000:** Pair automated price benchmarks with trim-specific market comps on premium and specialty inventory.

## Next Steps

- **Standardize model and trim text:** Parsing the raw `model` field into clean model and trim tiers is the biggest upgrade to improve accuracy above $35,000.
- **Combine with actual sale prices and days on lot:** Pairing listing prices with closed transaction prices and turn-time data will show which high-value segments deliver the best return on capital.
- **Add vehicle history and regional seasonality:** Incorporating accident/service records and local seasonal demand (such as winter 4WD demand) will make the model stronger as a daily appraisal tool.

---

## Repository Structure

```text
used-car-pricing/
├── README.md
├── used_car_pricing.ipynb   # Full CRISP-DM analysis, models, and client report
├── data/
│   └── vehicles.csv         # Kaggle used car listings dataset (426K rows)
└── images/                  # Visualizations generated by the notebook
```
