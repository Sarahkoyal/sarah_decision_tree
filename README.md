
# Product Demand Level Classification using Decision Tree

| | |
|---|---|
| **Name** | Sarah Benajir |
| **Algorithm** | Decision Tree |
| **Problem Type** | Classification |
| **Dataset** | sarah_decision_tree.xlsx |
| **Target Column** | demand_level (Low / Medium / High) |
| **Tools Used** | Python, Pandas, NumPy, Matplotlib, Seaborn, Scikit-learn, Google Colab |

---

## About the Project

A company needs to know how much demand a product will have, so that it can plan stock, advertising and discounts. In this project, we use product data (price, ad budget, customer rating, season and discount) to predict the **demand level** of a product as **Low, Medium or High**. A Decision Tree model learns simple rules from past data and uses them to make the prediction.

## Dataset

The dataset has **2000 rows** and **7 columns**.

| Column | Meaning |
|---|---|
| product_id | ID of each product |
| price_inr | Price of the product in ₹ |
| ad_budget_k | Advertising budget (in thousand ₹) |
| customer_rating | Customer rating from 1 to 5 |
| season | Season: Summer, Monsoon, Winter or Festive |
| discount_pct | Discount in % |
| demand_level | **Target**: Low, Medium or High |

## Data Cleaning

| Problem Found | What We Did |
|---|---|
| 23 duplicate rows | Dropped the duplicate rows |
| Season written in many ways (WINTER, winter, " Monsoon") | Removed extra spaces and made all words the same (Summer, Monsoon, Winter, Festive) |
| Null values (customer rating 87, season 89, discount 76) | Removed the rows with null values (243 rows) |
| Error values (ad budget −47 and 461.2, discount −7 and 296.4) | Kept only ad budget and discount between 0 and 100 (7 rows removed) |

After cleaning, the data has **1727 rows** (from 2000).

## Data Visualization

1. **Demand Level Count** – Most products have Medium demand (1068), then High (479), then Low (180).
2. **Season vs Demand Level** – In the Festive season, most products have High demand. In Summer, Monsoon and Winter, most products have Medium demand.
3. **Discount vs Demand Level** – Products with more discount have higher demand. The average discount is 27.1 % for High, 19.2 % for Medium and 7.2 % for Low demand.
4. **Confusion Matrix** – Shows the correct and wrong predictions of the model.
5. **Decision Tree Diagram** – Shows the rules the model learned.

## Model Building

1. Changed text into numbers:
   - season: Summer = 0, Monsoon = 1, Winter = 2, Festive = 3
   - demand_level: Low = 0, Medium = 1, High = 2
2. **X (input):** price_inr, ad_budget_k, customer_rating, season, discount_pct
3. **y (target):** demand_level
4. Split the data: 80 % for training (1381 rows) and 20 % for testing (346 rows)
5. Model: `DecisionTreeClassifier(max_depth=4, random_state=42)`

## Results

| Metric | Value |
|---|---|
| Accuracy | **99.13 %** |
| R² Score | 0.9260 (near 1) |
| MSE | 0.0260 (near 0) |
| MAE | 0.0145 (near 0) |

**Confusion Matrix:** Out of 346 test products, the model predicted **343 correctly**. All 37 Low and all 215 Medium products were correct. 91 out of 94 High products were correct (2 were predicted as Low and 1 as Medium).

**Which column is most important:**

| Column | Importance |
|---|---|
| discount_pct | 0.407 |
| season | 0.309 |
| ad_budget_k | 0.209 |
| customer_rating | 0.072 |
| price_inr | 0.003 |

**Example prediction:** For a product with price ₹2000, ad budget ₹30k, rating 4.0, Festive season and 30 % discount, the model says **Demand Level: High**.

## Key Findings

- **Discount is the most important column.** More discount brings higher demand.
- **The Festive season brings High demand.** Other seasons mostly have Medium demand.
- **A low ad budget leads to Low demand.** The average ad budget for Low-demand products is only ₹9.7k, compared with ₹26.5k for Medium.
- **Price has almost no effect** on demand in this data.

## Conclusion

We cleaned the data by removing duplicates, null values and error values, and by fixing the season spellings. Then we made graphs to understand the data and built a Decision Tree model. The model gives **99.13 % accuracy**, R² is near 1, and MSE and MAE are near 0. So the Decision Tree is a very good model for predicting the demand level of a product. Companies can use more discounts, festive-season offers and a good ad budget to increase demand.

## Files in this Repository

| File | Description |
|---|---|
| sarah_decision_tree.ipynb | Python notebook with all the code, graphs and results |
| sarah_decision_tree.xlsx | Dataset |
| README.md | Project description |

## How to Run

1. Open `sarah_decision_tree.ipynb` in Google Colab.
2. Upload `sarah_decision_tree.xlsx` in the **Files** panel on the left side.
3. Click **Runtime → Run all**.
