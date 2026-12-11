# Supply Chain Optimization

**[Project report (PDF)](report/Project_Report.pdf)** · [read it on GitHub](report/Project_Report.md)

Finding the cheapest way to ship from four warehouses to five regions, using linear programming in Python.

**Main finding:** the solver works, but the first comparison showed the "optimal" plan costing 64% **more** than before. The cause was two different cost formulas. Compared fairly, the plan is about 4% cheaper, on regions that are made up.

## Results

| | Cost of shipments as they were | Cost of the optimized plan | Change |
|---|---:|---:|---:|
| Notebook output | $1,377,925 | $2,259,414 | 64% higher |
| **Same cost formula on both sides** | **$1,377,925** | **$1,321,423** | **4.1% lower** |

The plan ships all 1,296,177 units and stays within every warehouse's stock. I added the second row in December 2026 as a check.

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

## Problems found and how I solved them

| Problem | How it showed up | Solution |
|---|---|---|
| The optimal plan looked worse | Savings came out at -63.97%, which an optimal plan should not do | The plan used the average of each order's cost per unit, so small, expensive orders counted too much. Total cost divided by total units gives the fair figure |
| No destinations in the data | There was nowhere to ship to | Random regions, with a fixed seed. This shows the method works but makes the saving meaningless in business terms |
| Cost does not follow distance | The correlation between distance and shipping cost is 0.00 | The numbers look randomly generated, so no conclusion about real routes is possible |
| Holding cost counted twice | The order-quantity formula takes 20% of a figure that is already a holding cost | Not fixed. Treat the order quantities as an example of the method |

## Run it

Open the [notebook](Supply_Chain_Optimization%20%281%29.ipynb) in Google Colab and upload `supply_chain_dataset.csv` when asked. There is also a [report](Supply_Chain_Optimization_Report.pdf) and a [slide deck](Supply_Chain_Optimization_Slides.pptx), which still has blank results.

## About this page

This is a 2025 learning project. The README was redrafted in December 2026 with an AI assistant (Claude), which checked it against the files in this repository.
