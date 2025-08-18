# Supply Chain Optimization

This project demonstrates how to optimize transportation and logistics costs using **Linear Programming** with Python and PuLP. It’s designed for portfolio presentation and stakeholder review.

---

## 📌 Executive Summary
The project models shipping decisions from **origins (plants/warehouses)** to **destinations (markets/DCs)** to minimize total logistics cost while satisfying capacity and demand constraints. The solution produces a **shipment plan per lane, total cost, utilization rates, and KPIs**.

---

## 🏢 Business Problem
- **Objective**: Minimize total transportation + handling costs.  
- **Constraints**:  
  - Origin capacity  
  - Destination demand  
  - Non-negativity  
  - Lane enable/disable as required  
- **Outputs**:  
  - Optimal shipment plan per lane  
  - Total cost  
  - Origin utilization  
  - Unmet demand (expected = 0 if feasible)  

---

## 📊 Dataset
The notebook references `supply_chain_dataset.csv` with the following fields:
- Origins and capacities  
- Destinations and demands  
- Per-lane unit transportation costs (plus optional lead time/emissions)  
- Lane enable flags or batch requirements (optional)  

---

## 🔎 Methodology
1. **Decision Variables**:  
   - `x[o,d]` = quantity shipped from origin `o` to destination `d`.  

2. **Model**:  
   - **Objective**: Minimize Σ (cost[o,d] × x[o,d])  
   - **Supply Constraints**: For each origin, Σ_d x[o,d] ≤ capacity[o]  
   - **Demand Constraints**: For each destination, Σ_o x[o,d] ≥ demand[d]  
   - **Non-negativity**: x[o,d] ≥ 0  

3. **Tech Stack**:  
   - pandas (data prep)  
   - PuLP (optimization modeling)  
   - matplotlib / plotly (visualization)  

---

## ✅ Exploratory Checks
- Data completeness & duplicates  
- Total capacity vs. total demand (feasibility check)  
- Lane coverage (all destinations have inbound lanes)  
- Cost validation (no negative or outlier costs)  

---

## 📈 Results & KPIs
- **Total optimized cost**: *To be filled after execution*  
- **Active lanes used**: *To be filled*  
- **Origin utilization rates**: *To be filled*  
- **Unmet demand**: 0 (feasible solution)  

---

## 💡 Business Impact
The optimized plan demonstrates how logistics costs can be reduced while ensuring all demands are met. Example insight:  
> “Our optimized plan reduces transportation cost by **X%**, while maintaining **100% demand fulfillment** and achieving **Y% capacity utilization**.”

---

## 🔮 Scenarios & Next Steps
- Capacity changes or temporary shutdowns  
- Fuel price surges (cost scaling)  
- Lane disruptions or new facilities  
- Adding carbon cost or service-level constraints  

---

## ⚙️ Reproducibility
1. Place `supply_chain_dataset.csv` next to the notebook.  
2. Install required libraries:  
   ```bash
   pip install pandas pulp matplotlib plotly
