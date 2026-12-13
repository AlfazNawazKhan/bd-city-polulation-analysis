# Bangladesh District Population Analysis (1991–2022)

An exploratory data analysis of Bangladesh's **64 districts** across **8 divisions**, using census population figures for 1991, 2001, 2011 and 2022. Built with Python, pandas, Matplotlib and Seaborn.

The notebook rolls district data up to the division level to answer questions such as: which division is the largest by area, how has population grown over three decades, and whether larger divisions are also more populous.

---

## Key Findings

| Question | Result |
| --- | --- |
| Which division has the most districts? | Dhaka (13), followed by Chattogram (11) and Khulna (10); Mymensingh and Sylhet have 4 each |
| Which division has the largest area? | Chattogram, at about 33,923 km² |
| Which division is the most populous (2022)? | Dhaka, at about 45.6 million |
| How fast has the population grown? | Total across all districts rose from about 111.5 million (1991) to about 169.8 million (2022), roughly **+52%** |
| Which divisions grew fastest (1991–2022)? | Dhaka (about +83%), Sylhet (about +60%), Chattogram (about +56%) |
| Which grew slowest? | Barisal (about +20%) |
| Are larger areas also more populous? | Only weakly. The correlation between district area and 2022 population is about 0.23 |

---

## Dataset

**File:** `bd_city_population.csv` (64 rows × 10 columns, no missing values, no duplicates)

| Column | Type | Description |
| --- | --- | --- |
| `Name` | text | District name |
| `Abbr.` | text | Three-letter district abbreviation |
| `Division` | categorical | One of 8 divisions (Barisal, Chattogram, Dhaka, Khulna, Mymensingh, Rajshahi, Rangpur, Sylhet) |
| `Established` | integer | Year the district was established |
| `Native` | text | District name in Bangla |
| `Area (km2)` | integer | District area in square kilometres |
| `Population_1991` | integer | Population in 1991 |
| `Population_2001` | integer | Population in 2001 |
| `Population_2011` | integer | Population in 2011 |
| `Population_2022` | integer | Population in 2022 |

> Despite the file name, each row is a **district**, not a city.

---

## Analysis Workflow

1. **Load and clean.** Read the CSV and drop the `Native` (Bangla name) column, which is not needed for the analysis.
2. **Districts per division.** Bar chart of district counts per division.
3. **Population by division and year.** Pivot table summing each census year by division, shown as a grouped bar chart.
4. **Area by division.** Total area per division, with a bar chart answering "Which division has the largest area in Bangladesh?".
5. **Area vs population.** Scatter plot of 2022 population against division area, coloured by division, exported as `plot.png`.
6. **Population per year.** A 2×2 grid of bar charts, one panel for each census year.
7. **Growth trend.** Line chart of population by division across the four census years.

---

## Tech Stack

- Python 3
- pandas
- NumPy
- Matplotlib
- Seaborn
- Jupyter Notebook

---

## Getting Started

### 1. Clone the repository

```bash
git clone <your-repository-url>
cd <your-repository-folder>
```

### 2. Install dependencies

```bash
pip install pandas numpy matplotlib seaborn jupyter
```

### 3. Check the file layout

Keep the CSV in the same folder as the notebook:

```
.
├── bd_city_population.ipynb
├── bd_city_population.csv
├── plot.png          # created when you run the notebook
└── README.md
```

### 4. Run the notebook

```bash
jupyter notebook bd_city_population.ipynb
```

Run all cells from top to bottom.

---

## Notes and Possible Improvements

- Division totals are sums of district figures, so they depend on the district boundaries used in the dataset.
- The scatter plot compares **division-level area** with **district-level population**, so points from the same division share one y-value. Plotting district area against district population, or division totals against division totals, would give a cleaner comparison.
- The 2×2 population panels and the growth line chart would read better with a shared y-axis and with divisions on the line chart's legend rather than the x-axis, so each division's trend is a line.
- Population density (population ÷ area) and percentage growth per division would be natural next metrics. For reference, Dhaka's 2022 density is roughly 2,200 people per km², about double most other divisions.

---

## Author

**Md. Alfaz Nawaz Khan Shrabon**
Diploma in Computer Science & Technology, Rajshahi Polytechnic Institute
Founder of DiplomaByte
