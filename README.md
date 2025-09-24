# prediction-of-road-traffic-accident-severity
# South Africa Road Accidents Dataset

This repository contains the South Africa Road Accidents dataset from Kaggle, along with scripts, analysis, and documentation. It is intended for use in data exploration, visualization, and modeling of road traffic safety.
you can download dataset from : https://www.kaggle.com/datasets/saurabhshahane/road-traffic-accidents

---

## Table of Contents

- [Dataset Description](#dataset-description)  
- [Data Fields / Schema](#data-fields--schema)  
- [Usage / Examples](#usage--examples)  
- [Prerequisites](#prerequisites)  
- [How to Set Up / Run](#how-to-set-up--run)  


---

## Dataset Description

- **Name**: South Africa Road Accidents Dataset  
- **Source**: Kaggle — “Car Accidents - South Africa Road Accidents Dataset” by user Velile. :contentReference[oaicite:0]{index=0}  
- **Time span**: Data is from the year 2017. :contentReference[oaicite:1]{index=1}  
- **Format**: Excel file (`South Africa Road Accidents Dataset - 2017.xlsx`) ~ ~44 KB. :contentReference[oaicite:2]{index=2}  
- **Purpose**: Records of road accidents in South Africa, useful for analyses such as accident frequency, severity, time-of-day effects, spatial distribution, correlation with environmental or road conditions, etc.  

---

## Data Fields / Schema

Below are typical columns you may find in the dataset. (Please verify with the actual file since exact names / data cleaning may change.)  

| Column | Description |
|---|---|
| Accident_ID | Unique identifier for the accident record |
| Date | Date on which the accident occurred |
| Time | Time of the accident |
| Location / Province / City | Spatial information — province or locality where it happened |
| Road_Type or Road_Condition | Type of road, surface condition, etc. |
| Weather | Weather conditions at time of accident |
| Vehicle_Type | The kind of vehicle(s) involved |
| Severity | Severity or type of injuries / fatalities |
| Number_of_Casualties | Number of people injured or killed |
| Other contributing factors | Eg. visibility, driver error, etc. |

---

## Usage / Examples

Here are some example tasks you might do with this dataset:

- Exploratory Data Analysis (EDA) to find which provinces have the highest accident counts  
- Time series plots: accidents by hour of day / day of week  
- Map visualizations to see spatial clusters of accidents  
- Correlation analyses: how weather/road condition affects severity  
- Predictive modeling: e.g. predicting severity or number of casualties from input features  

---

## Prerequisites

To work with this dataset and run the scripts, you’ll need:

- Python (>= 3.x)  
- Common data science libraries: `pandas`, `numpy`, `matplotlib` / `seaborn`, possibly `geopandas` if doing mapping  
- Jupyter Notebook or any IDE of your choice  

---

## How to Set Up / Run

1. Clone this repository:

   ```bash
   git clone https://github.com/yourusername/your-repo-name.git
   cd your-repo-name
Download the dataset from Kaggle and place the file (.xlsx) inside a folder named data/ (or whichever path you prefer). Make sure to follow Kaggle’s terms.

Install required Python packages:
    ```bash
    pip install -r requirements.txt


Run analysis notebooks or scripts. For example:

jupyter notebook notebooks/accident_analysis.ipynb
---



## Result and conclusion
It shows that using randomforest is best model to predict this project.Furthemore,The number of casualties, the type of car accident, and driving experience are absolutely related to the severity of the car accident.
The damage caused by speeding is far less than that caused by drunk driving
The weather does not have much influence, but it is mostly human factors that cause car accidents.
People with no education are more likely to have car accidents, which shows the impact of education on the road.
importance of safety





