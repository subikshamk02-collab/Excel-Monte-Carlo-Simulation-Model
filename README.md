## Monte Carlo Inventory Optimization Project
# Project Overview
This project applies Monte Carlo Simulation in Excel to optimize inventory management under uncertain demand conditions. Using real historical retail inventory data, the simulation models thousands of potential future demand scenarios, estimates the probability of stockouts, and identifies an optimal reorder point that balances service reliability and inventory holding cost.
# Dataset
The dataset contains real retail inventory and demand records with key fields including:
Date
Product ID
Inventory Level
Units Sold (Historical Demand)
Units Ordered
Historical demand data is used to understand demand behavior and variability.
# Methodology
Extracted historical demand (Units Sold) for a selected product.
Calculated:
Average demand
Standard deviation of demand
Generated 10,000 random demand scenarios using Monte Carlo Simulation.
Evaluated multiple reorder point levels.
Computed stockout probability for each reorder point.
Selected a reorder point that provides high service reliability with controlled inventory cost.
# Key Results
Monte Carlo simulation performed with 10,000 iterations.
Stockout probability decreases significantly as reorder point increases.
Reorder points below 350 units showed higher stockout risk.
Reorder points around 400–450 units achieved a low and acceptable stockout probability.
Recommended optimal reorder point is approximately 420 units.
# Achievements
Successfully implemented a realistic Monte Carlo inventory simulation model.
Achieved a low stockout probability while maintaining efficient inventory levels.
Demonstrated strong, data-driven inventory optimization.
# Project Deliverables
Excel Workbook including:
Demand summary
Monte Carlo simulation sheet
Stockout probability analysis
Reorder point optimization chart
Recommendation Report summarizing analysis, results, and final recommendation.
# Conclusion
Monte Carlo simulation proved to be an effective approach for managing inventory under uncertain demand. The recommended reorder point reduces stockout risk, improves service reliability, and supports smarter, data-based inventory decisions.
