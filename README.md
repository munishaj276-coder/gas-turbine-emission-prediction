# AI-Based Gas Turbine Emission Prediction (2026)

## Project Overview
This project uses Machine Learning to predict Carbon Monoxide (CO) emissions from gas turbine sensor data using a Random Forest Regression algorithm.

The system analyzes five years of gas turbine operational data (2011–2015) to identify emission patterns, estimate CO emission levels, and determine the key factors influencing emissions.

## Objectives
- Predict CO emissions using gas turbine sensor measurements.
- Analyze operational data from five years (2011–2015).
- Evaluate model performance using regression metrics.
- Identify important features influencing CO emissions.

## Dataset
**Source:** [UCI Machine Learning Repository – Gas Turbine CO and NOx Emission Dataset](https://archive.ics.uci.edu/dataset/551/gas+turbine+co+and+nox+emission+data+set)

The dataset contains gas turbine sensor readings and emission measurements collected between 2011 and 2015.

**Target Variable:** CO (Carbon Monoxide Emissions)

## Technologies Used
- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Random Forest Regressor
- Google Colab

## Methodology
1. Data Collection – Load gas turbine sensor datasets.
2. Data Preprocessing – Handle missing values, duplicates, and invalid records.
3. Feature Selection – Select relevant sensor parameters.
4. Model Training – Train a Random Forest Regression model.
5. Prediction – Estimate CO emission levels.
6. Evaluation – Measure model performance using MAE, RMSE, and R².
7. Feature Importance – Identify the major factors influencing CO emissions.

## Model Evaluation Metrics
- Mean Absolute Error (MAE)
- Root Mean Squared Error (RMSE)
- R-squared (R² Score)

## Project Structure
```text
AI-Based-Gas-Turbine-Emission-Prediction/
│
├── Gas_Turbine_Prediction.ipynb
├── data/
│   ├── gt_2011.csv
│   ├── gt_2012.csv
│   ├── gt_2013.csv
│   ├── gt_2014.csv
│   └── gt_2015.csv
│
├── README.md
└── requirements.txt
```

## Expected Outcomes
- Predict CO emission levels from gas turbine sensor data.
- Evaluate prediction accuracy using regression metrics.
- Understand important operational factors affecting emissions.
- Support data-driven gas turbine emission analysis.

## Future Enhancements
- Develop a real-time gas turbine emission monitoring system.
- Build an interactive dashboard for emission visualization.
- Deploy the trained model using Flask or FastAPI.

## Author
**Muneeswari J**

B.Tech – Artificial Intelligence and Data Science

## License
This project is intended for educational and research purposes.
