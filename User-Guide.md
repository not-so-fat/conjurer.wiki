# Objective

We aim to help you to perform data analytics smoothly on data prepared as pandas.DataFrame.
In this document, we will explain what is challenges on existing library to implement data pipeline, and how we want to solve them.

# Quick Start

## Installation

Please use `pip` to install
```
pip install conjurer
```

or you could use our notebook Docker image (which by default install conjurer) https://github.com/not-so-fat/notebook_docker.

## Usage

In below sample code we assume you imported our library as follows;
```
from conjurer import (
    eda,
    ml
)
```

### Load Data

To load CSV file as pandas.DataFrame, most popular method could be `pandas.read_csv`. However loaded data frame could have different dtype as you expected, especially for integer / timestamp. `eda.read_csv` has the same interface as `pandas.read_csv` but it try to infer whether each column is integer / timestamp additionally.

```
df = eda.read_csv("sample.csv")
```

### Get Basic Statistics

We often want to get basic statistics for prepared data set at first. You could use `pandas.DataFrame.describe`, we added some stats & plot histograms for each column.

```
stats_df = eda.check_stats(df)
```


### Visualize Data

### Feature Engineering (Under Development)
T.B.A.

### Machine Learning