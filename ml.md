# Motivation of ml

To perform model training on Python, scikit-learn is a great tool. In conjurer, the big motivations are
- To provide pandas interface
- To provide hyper parameters set

## AutoSplit[XGB|LGBM][Classifier|Regressor]

XGBoost, LightGBM are great boosting algorithm to achieve high accuracy quickly. For hyper parameter tuning, the number of estimators are one of key (to grow enough complex model / prevent overfit). Both algorithms implements "early stopping", which automatically stop growing boosting algorithm based on validation accuracy. But it is a bit hard to use in scikit learn [GridSearchCV|RandomizedSearchCV]. These class extend original sklearn interface of both algorithm to perform followings;
- Decide `n_estimators`; Automatically split input data set into training / validation and run `fit` to get `n_estimator` based on early stopping.
- `fit` with determined `n_estimators` with entire data set

## RandomizedSearchCV / GridSearchCV with pandas interface
