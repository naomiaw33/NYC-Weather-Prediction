# NYC Weather Prediction

Predicting next-day temperatures in Manhattan using recent temperature trends.

## Research Question

Can including recent temperature trends improve next-day temperature predictions in Manhattan, New York City?

## Dataset

This project uses ERA5 daily mean temperature data from 2009 to 2010 for Manhattan, New York City.

## Methods

The project compares several approaches to predicting the next day's temperature:

* **Baseline:** Tomorrow's temperature equals today's temperature.
* **Model A:** Linear regression using today's temperature.
* **Model B:** Linear regression using today's temperature and 3-day and 7-day rolling averages.
* **Model C:** Linear regression using the features from Model B plus the temperature change from yesterday to today.

## Project Notebooks

* `01\\\_weather\\\_data\\\_exploration.ipynb` - Exploratory data analysis
* `02\\\_feature\\\_engineering.ipynb` - Feature engineering and data preparation
* `03\\\_model\\\_training.ipynb` - Model training
* `04\\\_model\\\_evaluation.ipynb` - Model evaluation and results

## Results

The baseline model and Model C were evaluated on the held-out test set using Mean Absolute Error (MAE) and Mean Squared Error (MSE).



| Model                       | MAE (deg C) | MSE (deg C²) |

|-----------------------------|-------------|--------------|

| Baseline Model              |    **1.918**    |     6.891    |

| Model C (Linear Regression) |    1.974    |     **6.290**    |



The baseline model achieved a slightly lower MAE, while Model C achieved a lower MSE. Both methods generally followed the actual temperature trends, although larger prediction errors occurred during sudden temperature changes.



Overall, adding recent temperature trends did not consistently improve next-day temperature predictions compared with the baseline model. However, Model C's lower MSE suggests that the additional features may help reduce some larger prediction errors.

