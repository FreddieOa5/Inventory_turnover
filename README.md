# Pause 20 pairs: 5 of the 20 pairs hold 51% of the €615k above target

Python(NumPy, Pandas, Matplotlib), SQL

**Executive Summary**

LogiMax sells consumer electronics and small home appliances: 36 products,
from wired earphones to gaming laptops, across 10 warehouses in Comunidad de Madrid,
Cataluña, Andalucía, Comunitat Valenciana and País Vasco.The Spanish finance team
has raised a concern: more and more cash is tied up in stock, and a large share of it
sits in high-value products such as laptops, televisions and smartphones.
LogiMax has set a company-wide target of 61 days of stock, about six inventory turns
a year. That is in line with large European electronics retailers. It is one target for
all products, which is a simplification: in practice, different products can have different
replenishment needs

**My recommendation to the COO** Pause replenishment for 20 pairs of SKU from all 6 warehouses which amounts to €615k but the temporal pause can begin with iPhone in Malaga, Gaming laptop in Getafe, Premium ultraboook in El Prat, Midrange laptop, 16GB RAM in Madrid Centro and Gaming console in Alicante. They contribute to 51% (€313k) of the total €615k above target.

## The two decisions to answer

To answer the decisions, The decision rule applies, for a pair to be considered persistent the annual DOH was above 61 days in both 2024 and 2025 and for a replenishment pause to be recommend both the annual DOH for 2024 & 2025 and the  year-end days of supply is above 61 days.


### 1. Persistent excess inventory above target
![Table of Persistent Pairs](images/persistent_list_spain.png)

There are 27 pairs with persistent excess inventory between 2024 and 2025, amounting to 615k euros. Although these pairs show excess inventory we cannot completely decide to hold off replenishment for the subsequent year.


### 2. Pause replenishment for the 20 pairs above the target 

![Table of Replenishment Pause](images/replenishment_pause_list.png)
20 pairs have persistent excess inventory between 2024 and 2025, with year-end days of supply above target and a total value above target of €615k.

### 2.1 Begin pause replenishment with the 5 pairs
![Pause for the top 5 pairs](images/value_above_target_spain.png)

iPhone in Malaga, Gaming laptop in Getafe, Premium ultraboook in El Prat, Midrange laptop, 16GB RAM in Madrid Centro and Gaming console in Alicante contribute to 51% (€313k) of the total €615k above target.


### Recommendations

| Priority | Action | Expected impact | 
| ---| --- | --- |
| 1 | Start pause with the top 5 pairs above the target | It amounts to €313k of the total €615k | Will reduce further capital tied up in inventory from subsequent orders |


### Assumptions 
- Decision date: 31 December 2025. You make your recommendations based onthe inventory position at that date.
- Inventory target: 61 days of stock for all products.
- Demand: average daily sales in 2025 represent demand in the coming months.
- Replenishment: there are no outstanding purchase orders or contractual purchasing commitments that prevent a         temporary pause.
- Supply conditions: supplier lead times are short enough, compared with the remaining days of supply, for replenishment to resume before a stockout


### Limits
There are no order table which shows replenishment orders from 2024 to 2025 to determine how much would be saved if there is a temporary replenishment pause.

**What needs further investigation**
- How much can be saved in capital if there is a pause for the top 5 pairs and the remaining 15 pairs
- When can we resume replenishment for the paused SKU if demand suddenly changes 

### About the data
From a supply chain database(M1_T1_supply_chain_spain_v2.db) consisting of 5 tables i.e. warehouses, products, sales, inventory and inventory_levels.