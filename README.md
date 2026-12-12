<div align="center">

# 🛒 Olist: Designing an A/B Test for Smarter Seller Ranking

**Before you ship a ranking change to a marketplace, prove you can measure it. This repo is the full experiment design, ready to hand to engineering.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?logo=pandas&logoColor=white)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?logo=scipy&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?logo=jupyter&logoColor=white). 

</div>

---

## The problem

[Olist](https://olist.com/) connects thousands of small Brazilian sellers to big online storefronts. When several sellers offer the **same product**, the platform has to pick whose offer to show first (the "Buy Box" problem). The proposal is to rank competing sellers by their **past review score and on-time delivery** instead of a naive default, and to show it improves customer satisfaction **before** rolling it out.

## Why it's worth testing

| | |
|---|---|
| Products with competing sellers | **1,225** (only 3.7% of products) |
| …but their share of order line items | **12.8%** |
| …and of revenue | **13.6%** |
| Avg review gap, best vs worst seller on the *same* product | **0.44 stars** |
| Multi-seller products with a gap of 1+ star | **9.7%** |

Customers buying the identical product can get very different experiences depending on which seller they land on. That gap is what the new ranking would close.

## The experiment

```mermaid
flowchart LR
    A["96,478 delivered orders<br/>Kaggle Olist dataset"] --> B{"Touches a product<br/>with 2+ sellers?"}
    B -->|no| X["Out of scope<br/>no offer to rank"]
    B -->|yes| C["Eligible population<br/>12,676 orders · 12,517 customers"]
    C --> D["Randomize by CUSTOMER<br/>not order · 50/50 · fixed seed"]
    D --> E["Control · 6,340<br/>current ranking"]
    D --> F["Test · 6,336<br/>satisfaction-aware ranking"]
    E & F --> G["Balance check<br/>t-tests + category mix<br/>all p > 0.05 ✅"]
    G --> H["📋 Handoff table<br/>customer_unique_id → group"]
```

| Design choice | Decision |
|---|---|
| **Primary metric** | Average post-purchase review score (1–5), plus % of orders rated 4–5 |
| **Guardrails** | Order value, delivery days / on-time rate, repeat purchase rate |
| **Hypothesis** | H₀: no change in review score · H₁: the new ranking increases it · α = 0.05 |
| **Sample size** | Needs **1,692** at the tightest 2% margin of error. Each arm has **~6,300**, or **3.7× more than required** |
| **Randomization unit** | Customer, not order, so repeat buyers never see both rankings |
| **Duration** | At least 1–2 weeks, extended until significance or a confirmed null |

## Is the split fair? (balance check)

| Metric | Test | Control | p-value |
|---|---|---|---|
| Order value (R$) | 163.67 | 168.37 | 0.120 ✅ |
| Review score | 4.110 | 4.077 | 0.161 ✅ |
| Delivery days | 12.91 | 12.85 | 0.753 ✅ |
| Payment installments | 3.02 | 3.06 | 0.377 ✅ |

Across customer state, product category and payment type, the largest gap between groups is **0.8 percentage points**. Any difference after launch can be credited to the ranking change, not to a lopsided split.

<details>
<summary>📊 Target population vs. the rest of the platform</summary>

<img src="assets/target-vs-platform.png" alt="Order value, review score and delivery days: target vs rest of platform" width="900">

The target group skews slightly higher in order value, slightly lower in satisfaction and slightly slower in delivery, so there's room for improvement. Its geographic and payment mix tracks the whole platform, so results should generalize.
</details>

## Run it

```bash
pip install -r requirements.txt
jupyter notebook olist_experiment_design.ipynb
```

Data: the [Olist Brazilian E-Commerce dataset](https://www.kaggle.com/datasets/olistbr/brazilian-ecommerce) on Kaggle. It isn't included here, so put the 9 CSVs in the folder that `DATA_DIR` points to in the notebook.

---

Part of my MMAI coursework at the Schulich School of Business. **Yousif Sarmad** · [LinkedIn](https://www.linkedin.com/in/yousif-sarmad-16794692) · [GitHub](https://github.com/YousifSarmad)
