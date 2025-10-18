# Life Expectancy Prediction

## Project Overview

This project aims to predict life expectancy using a dataset containing health, economic, and demographic features from various countries. Two machine learning models, **Decision Tree Regressor** and **Random Forest Regressor**, are implemented to predict life expectancy and compare their performance. The project includes data cleaning, preprocessing, model training, evaluation, and visualization of results.

## Dataset

The dataset (*Life Expectancy Data.csv*) contains the following features:





- Country: Name of the country



- Year: Year of the data



- Status: Developed or developing country



- Life expectancy: Life expectancy in years (target variable)



- Adult Mortality: Probability of dying between 15 and 60 years per 1000 population



- infant deaths: Number of infant deaths per 1000 population



- Alcohol: Per capita alcohol consumption (litres of pure alcohol, age 15+)



- percentage expenditure: Health expenditure as a percentage of GDP per capita



- Hepatitis B: Hepatitis B immunization coverage among 1-year-olds (%)



- Measles: Number of reported measles cases per 1000 population



- BMI: Average Body Mass Index of the population



- under-five deaths: Number of under-five deaths per 1000 population



- Polio: Polio immunization coverage among 1-year-olds (%)



- Total expenditure: Government health expenditure as a percentage of total expenditure



- Diphtheria: DTP3 immunization coverage among 1-year-olds (%)



- HIV/AIDS: Deaths per 1000 live births due to HIV/AIDS (0–4 years)



- GDP: Gross Domestic Product per capita (USD)



- Population: Country population



- thinness 1-19 years: Prevalence of thinness among children/adolescents aged 10–19 (%)



- thinness 5-9 years: Prevalence of thinness among children aged 5–9 (%)



- Income composition of resources: Human Development Index component (0 to 1)



- Schooling: Average years of schooling

## Data Cleaning





- Removed extra spaces from column names.



- Replaced invalid zeros (e.g., in Life expectancy, GDP, Population) with NaN, as these cannot logically be zero.



- Imputed missing values: numeric columns with median, categorical columns with mode.



- Encoded categorical variables (Country, Year, Status) using LabelEncoder.

## Installation

To run this project, ensure you have Python 3.8+ installed. Install the required libraries using:
```bash
pip install pandas numpy scikit-learn matplotlib
```
## Prerequisites





- Python libraries: pandas, numpy, scikit-learn, matplotlib



- Dataset: Place Life Expectancy Data.csv in a data/ folder in the project directory.

## Usage





1. Clone the repository:
```
git clone https://github.com/your-username/life-expectancy-prediction.git
cd life-expectancy-prediction
```


2. Ensure the dataset (Life Expectancy Data.csv) is in the data/ folder.



3. Run the Python script (e.g., life_expectancy.py) to execute the analysis:
```
python life_expectancy.py
```
## Code Structure





- Data Loading: Reads the CSV file and inspects initial data.



- Data Cleaning: Handles missing values and invalid zeros.



- Preprocessing: Encodes categorical variables and splits data into training (80%) and test (20%) sets.



- Modeling:


    Decision Tree Regressor.
    Random Forest Regressor.



- Evaluation: Computes R² and RMSE for both models on test data.



- Visualization: Plots a Decision Tree (limited to depth 3) and a bar chart comparing R² and RMSE for both models.

## Results

- Decision Tree: Evaluates performance using R² and RMSE. Visualizes the tree structure to show feature importance.

- Random Forest: Evaluates performance using R² and RMSE, typically showing better generalization than the Decision Tree.

- Comparison: A bar chart compares R² (higher is better) and RMSE (lower is better) for both models.

Example output:
```
Model Performance Comparison:
Decision Tree - R²: 0.XXXX, RMSE: X.XXXX
Random Forest - R²: 0.XXXX, RMSE: X.XXXX
```
## Visualizations

- Decision Tree Plot: Visualizes the top 3 levels of the Decision Tree for interpretability.

- Performance Comparison: Bar charts display R² and RMSE for both models side by side.

## Notes

- The dataset may require additional preprocessing depending on its quality (e.g., handling outliers).

- Encoding Year as a categorical variable may not be ideal due to its ordinal nature; consider treating it as numeric in future iterations.

- Random Forest typically outperforms Decision Tree due to its ensemble nature, reducing overfitting.

## Acknowledgments





- Dataset source: [Kaggle](https://www.kaggle.com/datasets/vikramamin/life-expectancy-who), 
  License in kaggle: [CC0: Public Domain](https://creativecommons.org/publicdomain/zero/1.0/)


- Built using Python, scikit-learn, and Matplotlib.