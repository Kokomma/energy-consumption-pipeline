# Power BI setup

This repository generates synthetic Nigerian power-sector data. The dashboard is a local exploration workflow, not a live regulatory data feed.

## Connect to PostgreSQL

1. Start the database with `docker compose up -d`.
2. In Power BI Desktop, choose **Get data → PostgreSQL database**.
3. Use server `localhost:5432` and database `nigeria_energy_db`.
4. Select **Import** and choose these views:
   - `vw_disco_performance_monthly`
   - `vw_outage_saidi_saifi`
   - `vw_renewable_summary`

For the local demo, use the database credentials in your `.env` file. The default values are intended only for local development.

## Suggested visuals

- DisCo performance: line chart with `full_date` on the axis and `avg_loss_rate_pct` or `avg_hours_of_supply` as values; use `disco_name` as the legend.
- Outages: bar chart with `month_name` and `total_outages`, filtered by `disco_name` or `region`.
- Renewable generation: column chart with `year` and `total_generation_mwh`, grouped by `renewable_type`.

Use the report to explore the generated sample data. The figures are simulated and should not be presented as actual DisCo performance.
