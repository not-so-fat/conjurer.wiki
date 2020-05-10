# eda

## load CSV file

To use conjurer module, you need to load data as pandas.DataFrame. However when you load CSV file with `pandas.read_csv`, there are several issues;

### When integer column has null, it is considered as `float64`

pandas has data type Int64, which supports null value in it. However `pandas.read_csv` infer dtype for column with null as `float64`

### Data type for timestamp columns is not inferred

### Multiple dtypes could exist in a column

https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.errors.DtypeWarning.html