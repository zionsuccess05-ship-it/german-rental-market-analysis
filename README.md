Decoding the German Rental Market: Where Space Meets Affordability

An end-to-end Data Analytics project analyzing 250,000+ real apartment listings across Germany and North Rhine-Westphalia (NRW) using Python (pandas, seaborn), SQL (SQLite), and Looker Studio.
🔗 View Interactive Looker Studio Dashboard : https://datastudio.google.com/reporting/5e77e6bc-0fb7-4171-ac3a-22d350f58618

Research Questions

1. National Affordability: Which German federal states (Bundesländer) have the highest and lowest average rent per square meter (€/m²)?
2. Local NRW Value: How do mid-sized NRW university cities like Paderborn compare to major hubs like Cologne and Düsseldorf?
3. Amenity Cost Impact: How much extra do renters pay per square meter for an apartment with a built-in kitchen (Einbauküche)?

Tools & Workflow

• Data Cleaning & Feature Engineering (Python / pandas): Removed missing values, filtered extreme outliers (€150–€5,000 base rent; 12–300 m² living space), and engineered the standardized price_per_sqm (€/m²) metric.
• Exploratory Analysis (SQL / SQLite): Aggregated listings across federal states, NRW cities, and kitchen availability.
• Visualization (Seaborn & Looker Studio): Built static distribution visuals and an interactive dashboard with live state (regio1) and city (regio2) filters.

Key Findings

• National Leaders: Hamburg (€14.30/m²) and Berlin (€14.26/m²) are the most expensive states per square meter, while NRW averages €8.05/m² across 62,744 listings.
• NRW City Comparison: Paderborn (€8.07/m², avg rent €616) is ~43% cheaper per square meter than Cologne (€14.10/m², avg rent €978) and Düsseldorf (€12.71/m², avg rent €1,044).
• The "Kitchen Impact": Apartments with a pre-installed kitchen (has Kitchen = True) consistently command higher rent per m² across every state making furnished kitchens ideal for short stays (< 2 years), while buying a kitchen pays off over longer stays (2+ years).

📂 Repository Contents

• REDI_GERMAN_RENTAL_PROJECT NOTEBOOK BY BBS.ipynb — Full data cleaning, SQL queries, and Python visualizations.
• MAIN PROJECT BY BBS.pdf — Final Demo Day presentation slides.
