# Data Visualization

## Assignment 3: Final Project

# Toronto Beaches Water Quality Visualizations

For this assignment, I used the Toronto Beaches Water Quality dataset from the City of Toronto Open Data Portal (https://open.toronto.ca/dataset/toronto-beaches-water-quality/). The dataset contains daily E. coli measurements collected at several Toronto beaches, along with collection dates, beach names, and sampling site information.

## Visualization 2: Python Geographic Risk Map

### What software did you use?

I used Python in a Jupyter Notebook environment to create this visualization. I used the pandas library for cleaning and summarizing the dataset and matplotlib for plotting the final figure.

---

### Who is your intended audience?

The intended audience includes Toronto residents, beach visitors, families, tourists, environmental researchers, and public health organizations. The visualization is designed for a broad audience because it connects environmental data to real geographic locations that people recognize.

---

### What information or message are you trying to convey?

The purpose of this visualization is to show the geographic distribution of beach water quality risk across Toronto’s waterfront. Each point on the map represents a beach location. Marker size reflects the percentage of samples exceeding the Ontario safety guideline of 100 E. coli per 100 mL, while marker shape represents the overall risk category. Unlike the Excel line chart, which focuses on changes over time, this visualization communicates spatial patterns and highlights where higher-risk beaches are located geographically.

---

### What aspects of design did you consider when making your visualization? How did you apply them? With what elements of your plots?

I considered design choices that would help communicate environmental risk patterns clearly while minimizing cognitive overload. These included:

* **Visual hierarchy:** Larger markers represent beaches with higher percentages of unsafe samples, drawing attention to higher-risk areas first.
* **Geographic storytelling:** Longitude and latitude coordinates were used to place beaches approximately along Toronto’s waterfront, helping viewers connect the data to physical locations.
* **Accessibility:** Different marker shapes were used instead of relying only on color so viewers with color vision deficiencies could still distinguish risk categories.
* **Reducing clutter:** Earlier visualization attempts became overcrowded when all daily measurements were plotted. Aggregating measurements into beach-level summaries improved readability.
* **Legibility:** Labels, titles, gridlines, and legends were added to help viewers interpret the figure more easily.



---

### How did you ensure that your data visualizations are reproducible? If the tool you used to make your data visualization is not reproducible, how will this impact your data visualization?

The visualization is reproducible because every step is written in Python code. The script loads the dataset, converts columns into numeric format, removes missing values, calculates unsafe sample percentages, summarizes the data by beach, and generates the final figure. Anyone using the same dataset and Python libraries can recreate the visualization.

---

### How did you ensure that your data visualization is accessible?

I used different marker shapes so the visualization did not depend entirely on color. I also included clear labels, titles, gridlines, and legends to improve readability. A clean layout without unnecessary decoration was used to reduce visual clutter, and I scaled marker sizes carefully so beaches could still be distinguished without overlapping excessively.

---

### Who are the individuals and communities who might be impacted by your visualization?

This visualization may impact swimmers, families, tourists, and Toronto residents who use local beaches recreationally. It may also be relevant for public health agencies, environmental advocacy groups, and city planners monitoring waterfront conditions. Beaches that appear consistently higher-risk could influence how communities perceive environmental quality and recreational safety.

---

### How did you choose which features of your chosen dataset to include or exclude from your visualization?

I included beachName, eColi, x (longitude), and y (latitude) because these variables were necessary to calculate contamination risk and position beaches geographically. I excluded collectionDate, comments, and siteNam because the visualization focused on overall spatial risk patterns rather than daily temporal changes or individual sampling locations.

---

### What ‘underwater labour’ contributed to your final data visualization product?

The invisible labour included cleaning missing values, converting E. coli and coordinate columns into numeric formats, defining unsafe contamination thresholds, calculating beach-level summaries, experimenting with several different chart types, revising earlier overcrowded visualizations, adjusting marker sizes and labels, and refining the layout to improve readability and accessibility.

