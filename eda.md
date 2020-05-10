# eda

## Method list

- `eda.read_csv(buffer_or_filepath, **kwargs)`
- `eda.check_stats(df, skip_histogram=True)`
- `eda.get_columns_in_dfs(df_list, name_list)`
- `eda.get_fk_coverage(fk_df, k_df, fk_columns, k_columns, do_print=True)`
- `eda.get_unique_values(df, columns)`
- `eda.plot_histogram(array, data_type, num_bins=50, normalize=False, minv=None, maxv=None, title=None, layout={})`
- `eda.plot_scatter(xarray, yarray, xname=None, yname=None, mode="markers", same_scale=False, xerror=None, yerror=None, layout={})`

## load CSV file

To use conjurer module, you need to load data as pandas.DataFrame. However when you load CSV file with `pandas.read_csv`, there are several issues;

### When integer column has null, it is considered as `float64`

pandas has data type Int64, which supports null value in it. However `pandas.read_csv` infer dtype for column with null as `float64`

### Data type for timestamp columns is not inferred

### Multiple dtypes could exist in a column

https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.errors.DtypeWarning.html