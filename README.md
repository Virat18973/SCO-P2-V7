# Sinter Burden Control — V31.9 Final

Run:
`streamlit run app.py`

The package preserves the existing industrial dashboard structure while
integrating the v31.9 optimizer.

Key behaviour:
- One merged Raw Material Input table: chemistry + moisture + price + stock + Tech Min/Max + availability.
- Chemistry can be edited in the dashboard.
- Material_Role controls Primary_Iron_Ore / Alternative_Iron_Ore / Other.
- Alternative ores are OFF by default; ON means eligible, not forced.
- IOL Fines = exactly 8% of total burden, including Coke.
- BF Returns = exactly 17% of total burden, including Coke.
- Dry and Wet specific consumption are displayed below the main dashboard tables.
- Main read-only tables are statically rendered to avoid inner vertical scrollbars.
- Manual Burden Control is table-based.
- User changes become fixed constraints and the remaining materials are re-optimized.
- The theoretical optimizer baseline is never overwritten.
