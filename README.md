# World Happiness Report: Global Happiness Overview

An interactive **Tableau** dashboard exploring global happiness levels, economic prosperity, freedom, healthy life expectancy, and perceptions of corruption across countries and world regions, based on the World Happiness Report dataset.

## Dataset
This project uses the [World Happiness Report 2024 (Yearly Updated)](https://www.kaggle.com/datasets/jainaru/world-happiness-report-2024-yearly-updated) dataset from Kaggle.

## Visualizations

1. **Map by Country (World)**  
   Geographic map displaying the average **Ladder Score** (and other selectable metrics) for all countries worldwide.

2. **Map by Country (Europe)** *(standalone sheet, not included in the main dashboard)*  
   Focused geographic map displaying the average **Ladder Score** exclusively for European countries.

3. **Happiness Score by Region (Barplot)**  
   Bar chart comparing each region's average Ladder Score with the global average. Bars are color-coded from **red** (well below the global average) to **green** (well above the global average).

4. **Log GDP per Capita vs. Happiness Score (Scatterplot)**  
   Scatterplot showing the correlation between `Ladder score` and `Log GDP per capita`. Colors distinguish regions above and below the global average.

5. **Corruption and Happiness**  
   Analyzes the relationship between the average Ladder Score and `Perceptions of corruption`. Corruption levels are arbitrarily divided into three tiers (**Low**, **Medium**, **High**). Each tier is represented by a circle whose radius is proportional to the number of countries belonging to that tier.

## Calculated Fields

### 1. Dynamic Metric Selection
Allows users to select the metric of interest displayed on **Map by Country (World)**:

```sql
CASE [Select Metric]
    WHEN "Ladder" THEN [Ladder score]
    WHEN "GDP" THEN [Log GDP per capita]
    WHEN "Life" THEN [Healthy life expectancy]
    WHEN "Freedom" THEN [Freedom to make life choices]
    WHEN "Corruption" THEN [Perceptions of corruption]
END
```

### 2. Above vs. Below Global Average
Distinguishes countries with an average Ladder Score above or below the global average (`5.653`):

```sql
IF [Ladder score] >= 5.653 THEN "Above global average"
ELSE "Below global average"
END
```

## Filters, Sets & Hierarchies

- **Filter 1 — Metric Selector:** Users can select the metric of interest in the first visualization (`Map by Country`).
- **Filter 2 — Top Happiest Countries:** From a table displaying the average Ladder Score for all countries, users can filter the top `n` countries (`n <= 20`) with the highest average Ladder Score.
- **Set:** `Regions above average`
- **Hierarchy:** `Regional indicator` → `Country name`

## Tools Used
- **Tableau**
