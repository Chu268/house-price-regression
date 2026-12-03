# House Price Regression

Estimate house prices from property features such as floor area, room counts and renovation status.

## Approach

Compared linear, tree-based and other regression models, then tuned Lasso and Random Forest on the coursework’s split. Used RMSE and R² to compare predictions.

## Findings

- The randomized-search Random Forest reached **R² = 0.551** and **RMSE = 130,118.33** in the dataset’s price units.
- The untuned Random Forest had **R² = 0.473** and **RMSE = 140,953.22**. Lasso tuning left R² at about **0.508** on the saved test split.
- The dataset-specific error is large enough to matter for individual properties. The notebook evaluates model performance within this coursework dataset.

## Explore the notebook

Open [house-price-regression.ipynb](./house-price-regression.ipynb) to read the analysis and see the saved results.

```bash
python -m pip install -r requirements.txt
jupyter lab
```

The included `housing_price_data.csv` comes from the [combined project](https://github.com/Chu268/factory-status-and-house-price-prediction). The target is `Price ($)`.

## Saved visual result

![House area and price in the coursework dataset](./area-versus-price.webp)
