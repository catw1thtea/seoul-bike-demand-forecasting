# Seoul bike demand forecasting

How accurately can we predict the number of bikes rented in Seoul one hour ahead? Does the previous hour’s weather improve a forecast that already uses the calendar and recent rentals?

In November 2018, a random forest using the hour, day of week, rental history and previous-hour weather missed by **65.4 rentals per hour on average**, compared with **190.6** for a forecast that repeated the previous hour’s count. Adding weather to the calendar and rental history model reduced its error from **65.6 to 65.4**. These results cover the 648 hours when the service operated that month.

## Notebooks

1. [Exploratory data analysis](notebooks/seoul_bike_eda.ipynb) checks data quality, explains zero-rental hours and compares weekday and weekend patterns.
2. [Modeling and write-up](notebooks/seoul_bike_modeling.ipynb) describes the research question, time-based split, two benchmarks and four random forest variants. It includes validation and test scores, an observed-versus-predicted plot, error analysis and conclusions.

## Data

Sathishkumar V. E. (2020), *Seoul Bike Sharing Demand*. UCI Machine Learning Repository. The [original CSV](data/SeoulBikeData.csv) contains 8,760 hourly observations from December 1, 2017 through November 30, 2018, including rental counts, weather and service status. The CSV is included in its original Latin-1 encoding. [Dataset and DOI](https://doi.org/10.24432/C5F62R) · [CC BY 4.0 license](https://creativecommons.org/licenses/by/4.0/)

## Run locally

From a terminal with Python 3.14 installed, run the commands below. The analysis was tested with the package versions in the installation command.

```sh
git clone https://github.com/catw1thtea/seoul-bike-demand-forecasting.git
cd seoul-bike-demand-forecasting
python3 -m venv .venv
source .venv/bin/activate
python -m pip install jupyterlab pandas==3.0.6 numpy==2.5.3 matplotlib==3.11.2 scikit-learn==1.9.1
python -m jupyterlab
```

Open each notebook under `notebooks/` and choose **Run All Cells**. Both notebooks read the included CSV independently and contain saved outputs for viewing on GitHub.
