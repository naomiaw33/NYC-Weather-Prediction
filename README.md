# NYC Weather Prediction
Predicting next-day temperatures in Manhattan using recent temperature trends.

## Research Question
Can including recent temperature trends improve next-day temperature predictions in Manhattan, New York City?

## Dataset
This project uses ERA5 daily mean temperature data from 2009 to 2010 for Manhattan, New York City.

## Methods
The project compares several approaches to predicting the next day's temperature:

- **Baseline:** Tomorrow's temperature equals today's temperature.
- **Model A:** Linear regression using today's temperature.
- **Model B:** Linear regression using today's temperature and 3-day and 7-day rolling averages.
- **Model C:** Linear regression using the features from Model B plus the temperature change from yesterday to today.

If time permits, a small neural network may also be trained to compare its performance with the linear regression models.

## Project Notebooks
- `01_weather_data_exploration.ipynb` - Exploratory data analysis
- `02_feature_engineering.ipynb` - Feature engineering and data preparation
- `03_model_training.ipynb` - Model training
- `04_model_evaluation.ipynb` - Model evaluation and results

## Results
Results will be added as the project progresses.