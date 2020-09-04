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



```
df = eda.read_csv("sample.csv")
```

