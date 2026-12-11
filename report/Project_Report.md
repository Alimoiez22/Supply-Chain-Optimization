# Supply Chain Optimization

Finding the cheapest way to ship with linear programming

**Ali Moiez** | Operations research project, 2025

[Download as PDF](Project_Report.pdf) | [Repository](https://github.com/Alimoiez22/Supply-Chain-Optimization)

I used linear programming to plan shipments from four warehouses to five regions. Compared fairly, the plan costs 4.1% less. The regions are made up, so this shows the method, not a real saving.

| 4.1% | 5,000 | 4 | 5 |
|---|---|---|---|
| lower cost, same formula | orders | warehouses | regions, assigned at random |

## The problem

A company with several warehouses needs the cheapest way to meet demand without running out of stock.

## Results

| | Before | Optimized plan | Change |
|---|---:|---:|---:|
| First notebook output | $1,377,925 | $2,259,414 | 64% higher |
| **Same cost formula on both sides** | **$1,377,925** | **$1,321,423** | **4.1% lower** |

An optimal plan that costs more was a warning: the two sides used different cost formulas. With the same one, the plan is cheaper. It ships all 1,296,177 units and stays within every warehouse's stock.

## Charts

![Supply chain charts, drawn in December 2026 from the project's dataset](supply-dashboard.png)

*Supply chain charts, drawn in December 2026 from the project's dataset*

## Data

5,000 orders with warehouse, stock, demand, cost and distance.

## Tools

| Tool | What I used it for |
|---|---|
| Python, pandas, NumPy | Data preparation and cost tables |
| PuLP with the CBC solver | Linear programming |
| Plotly, Matplotlib | Charts and a small dashboard |
| Google Colab | Running the notebook |

## How I built it

1. **Checked the data:** 5,000 orders with warehouse, product, stock, demand, cost, distance and delivery time. Nothing was missing.
2. **Added destinations.** The file has none, so each order was given one of five regions at random.
3. **Built a cost table** per warehouse and region.
4. **Set up the model:** minimise total cost, never ship more than a warehouse holds, and meet every region's demand.
5. **Solved it** with PuLP, which returned an optimal plan.
6. **Added stock rules:** economic order quantity, safety stock at about 95% service, and reorder points.

## Problems found and how they were handled

| Problem | How it showed up | Solution |
|---|---|---|
| The optimal plan looked worse | Savings came out at -63.97%, which an optimal plan should not do | The plan used the average of each order's cost per unit, so small, expensive orders counted too much. Total cost divided by total units gives the fair figure |
| No destinations in the data | There was nowhere to ship to | Random regions, with a fixed seed. This shows the method works but makes the saving meaningless in business terms |
| Cost does not follow distance | The correlation between distance and shipping cost is 0.00 | The numbers look randomly generated, so no conclusion about real routes is possible |
| Holding cost counted twice | The order-quantity formula takes 20% of a figure that is already a holding cost | Not fixed. Treat the order quantities as an example of the method |

## Limits

- Regions were assigned at random, because the file has no destinations.
- Cost does not depend on distance in this file, so the numbers look randomly generated.
- The stock rules count holding cost twice, so treat them as an example.

## How this was built

This is a 2025 learning project. Its README was redrafted in December 2026 with an AI assistant (Claude), which checked it against the files in the repository.

---

Report drafted in December 2026 with an AI assistant (Claude) from this repository's documentation and result files.
