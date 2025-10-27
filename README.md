# 🌎 Global Warming Data Dashboard

This project is an **interactive dashboard** built in a Jupyter Notebook environment to visualize key global warming and climate change indicators. It uses **Pandas** for data processing and **Plotly Express** for generating dynamic, interactive charts.

-----

## 🚀 Project Overview

The dashboard allows a user to explore data from the `global_warming_dataset.csv` by selecting different metrics, visualization types, and time points.

### Key Features:

  * **Dynamic Visualization:** Choose between **Line Plots** (Time Trends), **Bar Charts** (Country Comparisons), and **Choropleth Maps** (Geographical View).
  * **Metric Selection:** Analyze various metrics such as `temperature_anomaly`, `co2_emissions`, `sea_level_rise`, `gdp`, and more using a dropdown selector.
  * **Time Control:** Use a slider to select a specific year for geographical or comparative analysis.
  * **Interactive Charts:** All visualizations are powered by Plotly, allowing users to zoom, pan, and hover over data points for detailed information.

-----

## 📂 File Structure

The project primarily consists of a single execution flow within a Jupyter Notebook:

| File/Variable | Description |
| :--- | :--- |
| `global_warming_dataset.csv` | The raw dataset containing country-year observations for various climate indicators. |
| `TEST_FILE_PATH` | The local path variable where the CSV is stored (e.g., `D:\archive (1)\global_warming_dataset.csv`). |
| `df` | The main Pandas DataFrame used for all visualizations after loading and cleaning. |
| `metric_selector` | `ipywidgets.Dropdown` for choosing the variable to plot. |
| `year_slider` | `ipywidgets.IntSlider` for selecting the year of observation. |
| `generate_visualization` | The Python function containing the core Plotly logic to render charts. |

-----

## 🛠️ Setup and Installation

### 1\. Requirements

The following Python libraries are required:

```bash
pip install pandas plotly ipywidgets jupyter
```

### 2\. Running the Project

1.  **Place the Data:** Ensure the `global_warming_dataset.csv` file is located at the path defined in the notebook (e.g., `D:\archive (1)\`).
2.  **Open the Notebook:** Launch Jupyter Notebook or JupyterLab.
3.  **Execute Cells:** Run the notebook cells sequentially:
      * **Cell 1:** Defines the `load_data` function.
      * **Cell 2:** Defines file paths, loads the data, cleans column names, and calculates widget parameters (`min_year`, `max_year`, `metric_cols`).
      * **Cell 3:** Defines the interactive widgets (`metric_selector`, `year_slider`, etc.).
      * **Cell 4:** Defines the `generate_visualization` function (Plotly logic).
      * **Cell 5:** Displays the final interactive dashboard using `ipywidgets.interactive`.

-----

## ⚙️ Dependencies

| Library | Purpose |
| :--- | :--- |
| **Pandas** | Data loading, cleaning, manipulation, and aggregation. |
| **Plotly Express** | Generating all statistical and geographical visualizations. |
| **Ipywidgets** | Creating the interactive elements (dropdowns, sliders) that control the visualization. |
| **OS** | Used for checking file path validity before loading data. |
