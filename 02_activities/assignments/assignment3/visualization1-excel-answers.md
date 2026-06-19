# Data Visualization

## Assignment 3: Final Project

# Toronto Beaches Water Quality Visualizations

For this assignment, I used the Toronto Beaches Water Quality dataset from the City of Toronto Open Data Portal (https://open.toronto.ca/dataset/toronto-beaches-water-quality/). The dataset contains daily E. coli measurements collected at several Toronto beaches, along with collection dates, beach names, and sampling site information.

## Visualization 1: Excel Longitudinal E. coli Levels

### What software did you use?

I used Microsoft Excel. I created a PivotTable to calculate the average E. coli level by year and beach, then used a multi-line chart to show changes over time.

---

### Who is your intended audience?

My intended audience is Toronto residents, beach visitors, public health workers, and environmental groups who want to understand long-term beach water quality trends.

---

### What information or message are you trying to convey?

This visualization shows how average E. coli levels changed over time across Toronto beaches. It communicates that some beaches have consistently higher E. coli levels than others, and that water quality can vary substantially between years.

---

### What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots?

I used a line chart because the main goal was to show change over time. I aggregated daily site-level measurements into yearly beach averages to reduce clutter. I used a legend, axis labels, gridlines, and a clear title to make the chart easier to interpret. This supports cognitive load theory because simplifying the raw data helps viewers focus on the main trend rather than thousands of individual measurements.

---

### How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization?

Excel is only partly reproducible because some steps, such as chart formatting, may be manual. To improve reproducibility, I documented the steps used: clean missing E. coli values, group by year and beach using a PivotTable, calculate average E. coli, then insert a line chart.

---

### How did you ensure that your data visualization is accessible?

I used a clear title, readable axis labels, gridlines, and a legend. I avoided unnecessary 3D effects or decorative styling. I also tried to avoid relying only on color by using labels and consistent chart structure. This follows accessibility best practices, including the importance of readable contrast.

---

### Who are the individuals and communities who might be impacted by your visualization?

This visualization could affect Toronto swimmers, families, tourists, and communities near beaches. It may also be useful for public health agencies and environmental organizations communicating water quality risks.

---

### How did you choose which features of your chosen dataset to include or exclude from your visualization?

I included collectionDate, beachName, and eColi because they directly support the time-series question. I excluded comments, geometry, x, y, and siteName because the chart focuses on beach-level yearly trends rather than exact sampling locations.

---

### What ‘underwater labour’ contributed to your final data visualization product?

The invisible labour included cleaning missing values, converting dates into years, creating a PivotTable, correcting numeric formatting, testing different chart types, and refining the legend and axis labels.
