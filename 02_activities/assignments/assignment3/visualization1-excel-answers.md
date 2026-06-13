# Data Visualization

## Assignment 3: Final Project

# Toronto Beaches Water Quality Visualizations

For this assignment, I used the Toronto Beaches Water Quality dataset from the City of Toronto Open Data Portal (https://open.toronto.ca/dataset/toronto-beaches-water-quality/). The dataset contains daily E. coli measurements collected at several Toronto beaches, along with collection dates, beach names, and sampling site information.

## Visualization 1: Excel

### What software did you use to create your data visualization?

I used Microsoft Excel to create this visualization. PivotTables were used to aggregate the data by year and beach, and a multi-line chart was used to display changes in average E. coli levels over time across Toronto beaches.

---

### Who is your intended audience?

The intended audience includes Toronto residents, beach visitors, environmental researchers, and public health officials. The visualization is designed for viewers who want to compare long-term water quality trends across beaches in an accessible and familiar format.

---

### What information or message are you trying to convey with your visualization?

The visualization shows how average E. coli levels have changed over time at different Toronto beaches. By comparing yearly averages across beaches, the chart highlights which beaches tend to experience higher contamination levels and whether water quality appears relatively stable or variable over time. The visualization also demonstrates that some beaches consistently report higher E. coli measurements than others.

---

### What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots?

Several design principles were considered when creating the chart:

* **Use of line graphs:** A line graph was chosen because it effectively communicates trends over time.
* **Color differentiation:** Different colored lines were used for each beach so viewers could distinguish beaches more easily.
* **Simplified aggregation:** Instead of plotting every daily measurement, yearly averages were used to reduce clutter and improve readability.
* **Gridlines and axis labels:** Gridlines and clear labels were added to help viewers estimate values and interpret the chart accurately.
* **Legend placement:** The legend was positioned outside the main plotting area to reduce overlap with the data.

These choices helped reduce visual clutter and improved the viewer’s ability to compare beaches across years.

---

### How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization?

Excel is less reproducible than programming-based tools because some cleaning and formatting steps may be performed manually. To improve reproducibility, I documented all aggregation and formatting steps used to create the visualization, including how PivotTables were constructed and how yearly averages were calculated.

Although another user could recreate the visualization using the same dataset and instructions, manual workflows increase the possibility of inconsistencies or undocumented changes.

---

### How did you ensure that your data visualization is accessible?

Accessibility considerations included:

* using readable font sizes,
* including clear axis labels and titles,
* selecting distinguishable line colors,
* reducing clutter by aggregating yearly averages,
* and avoiding unnecessary visual effects or decorations.

The chart was designed so viewers could understand the main trends without requiring advanced statistical knowledge.

---

### Who are the individuals and communities who might be impacted by your visualization?

The visualization may impact swimmers, families, tourists, and local residents who use Toronto beaches recreationally. Public health organizations and environmental advocacy groups may also use similar visualizations to communicate water quality concerns and beach safety trends. Communities located near beaches with consistently elevated E. coli levels may be particularly affected.

---

### How did you choose which features of your chosen dataset to include or exclude from your visualization?

I included:

* collectionDate,
* beachName,
* and eColi measurements.

These variables were directly relevant for analyzing changes in water quality over time.

I excluded:

* geographic coordinates,
* comments,
* and individual site-level identifiers.

These fields were excluded because the visualization focused on broader beach-level temporal trends rather than precise geographic sampling locations.

---

### What ‘underwater labour’ contributed to your final data visualization product?

A significant amount of invisible work contributed to the final visualization. This included:

* cleaning missing values,
* converting dates into yearly groupings,
* correcting numeric formatting issues,
* creating PivotTables,
* experimenting with different chart types,
* reducing clutter from earlier versions of the visualization,
* and refining labels, legends, and formatting to improve readability.