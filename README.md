# 🛒 CartIQ: Customer Segmentation & Retention Strategy from Instacart Orders

**A grocery app has millions of orders but no answer to three questions: who are our loyal customers, when do they start to drift away, and what do they buy together? CartIQ answers them from Instacart's public order history and turns the answers into a retention playbook.**

![CartIQ dashboard](https://github.com/user-attachments/assets/4c639458-f04e-47f4-9bdc-b556dc349b79)

---

## Recommendations

| Finding | What to do |
|---|---|
| RFM scoring separates a small, **high-frequency loyal tier** from occasional shoppers | Build a VIP programme around this tier before chasing new users |
| The data records gaps between orders only up to **30 days** (longer gaps are capped at 30), so a 30-day gap is the clearest drift signal available | Proposed rule: treat 30 days as the churn trigger and start **win-back offers at day 21** (a playbook threshold, not yet back-tested) |
| Demand peaks on **Sunday, 10 AM–12 PM** | Schedule promotions and flash sales in that window |
| Fresh produce is bought together: **Bag of Organic Bananas → Organic Strawberries** appears 1.7× more often than chance (lift 1.69) | Bundle and cross-sell produce pairs on the cart page |

## How I got there

1. **Clean and join** orders, products, aisles and departments, and check missing values.
2. **Explore demand:** orders by day of week and hour, top departments, overall reorder ratio.
3. **Segment customers with RFM:** recency (average days between orders) and frequency (order count), scored 1–5 each and combined into an RFM score. Monetary is set to the overall average basket size in this version, so the tiers are driven by recency and frequency.
4. **Find product affinities:** Apriori association rules (support, confidence, lift) on a 20,000-order sample.
5. **Export for BI:** customer RFM segments and product reorder probabilities written to CSV for the dashboard.

## Run it

1. `pip install pandas numpy matplotlib seaborn mlxtend`
2. Put the Instacart CSVs in the repo folder. `aisles.csv`, `departments.csv`, `products.csv` and `order_products__train.csv` are included; download the two large files below.
3. Open `Retails Sales Analysis.ipynb` and run all cells.

| Large file | Link |
|---|---|
| `orders.csv` | [download](https://drive.google.com/file/d/17n_c6GVoPmXK4PB5FTSz_7j3lwhpAU6_/view?usp=sharing) |
| `order_products__prior.csv` | [download](https://drive.google.com/file/d/1j6HodLJPPB8bkUh8b9KihKBNGsKa1mXh/view?usp=sharing) |

## Next steps

- Turn RFM scores into named segments (Champions, At Risk, Hibernating) with a size and value for each
- Back-test the 30-day churn and 21-day win-back thresholds against actual return rates
- Use each customer's own basket size for the Monetary score
- Publish the dashboard so it can be explored without running the notebook

**Stack:** Python · pandas · NumPy · mlxtend (Apriori) · matplotlib / seaborn · Power BI export
