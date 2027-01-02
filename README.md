# Not So Small ML

A collection of small, end-to-end machine learning projects, each living in its own folder within this single repository.

Companion to [How-To-Make-ML](https://github.com/gabrielaslomiany/How-To-Make-ML), that repo covers general ML concepts and workflow, this one is where those ideas get applied to actual projects (including Kaggle competitions). Keeping every project here instead of in separate repos makes them easier to browse, compare, and maintain.

Each project folder is self-contained: its own notebook(s), data, README, and (where needed) dependencies.

## Projects

| Project | Task | Description | Best result | Status |
|---|---|---|---|---|
| [Students' Dropout and Academic Success](Students%27%20Dropout%20and%20Academic%20Success/README.md) | Multiclass classification | Predicting whether a student drops out, stays enrolled, or graduates (UCI, 4,424 students). Leak-free preprocessing pipelines; Logistic Regression baseline vs. tuned Random Forest and XGBoost. | XGBoost (tuned): macro ROC-AUC 0.888 | Ongoing |
| [Gold Price Prediction](Gold%20Price%20Prediction/README.md) | Regression, time series | Two notebooks: predicting gold ETF price from market indicators (2008-2018), and testing whether Bitcoin acts as "digital gold" using correlations, an event study, a safe haven regression, and volatility forecasting (incl. a PyTorch LSTM). | Price: Gradient Boosting (tuned), MAPE 0.73%<br>BTC volatility: LSTM, MAE 15% below baseline | Complete |
| [Kaggle Predicting Employee Attrition](Kaggle%20Predicting%20Employee%20Attrition/) | Binary classification | Predicting employee attrition from job, pay, and engagement features (about 700k training rows). Initial data checks done, preprocessing and modeling still to come. | - | Ongoing |
| [Kaggle Credit Card Fraud](Kaggle%20Credit%20Card%20Fraud/README.md) | Binary classification | Detecting fraudulent transactions in highly imbalanced data (1.7% fraud). Fraud rate analysis, feature engineering, and comparison of linear and tree-based models. Side goal: more object-oriented code. | Logistic Regression (balanced): ROC-AUC 0.941 | Ongoing |
| [Kaggle Airline Satisfaction](Kaggle%20Airline%20Satisfaction/README.md) | Binary classification | Playground Series S6E10: predicting passenger satisfaction from demographics, trip details, delays, and service ratings. Comparison of three untuned baseline models. | XGBoost: ROC-AUC 0.957 | Complete |
| [Kaggle Electric Vehicle Purchases](Kaggle%20Electric%20Vehicle%20Purchases/README.md) | Binary classification | Playground Series S6E9: predicting EV purchases from demographic, financial, and lifestyle features. Shared preprocessing pipeline, model comparison, and randomized search tuning. | XGBoost (tuned): ROC-AUC 0.942 | Complete |
| [Kaggle Smartphone Addiction](Kaggle%20Smartphone%20Addiction/README.md) | Binary classification | Playground Series S6E8: predicting smartphone addiction from behavioral and demographic features, with missing values in every feature handled by sklearn pipelines. | XGBoost: ROC-AUC 0.962 | Complete |
| [Phishing Websites](Phishing%20Websites/README.md) | Binary classification | Detecting phishing sites from URL and page features (UCI). Covers duplicate rows, train/test leakage, and conflicting labels; see the [summary](Phishing%20Websites/SUMMARY.md). | XGBoost (tuned): accuracy 95.6%, ROC-AUC 0.992 | Complete |
| [Alzheimer Detection](Alzheimer%20Detection/README.md) | Classification | Classifying Alzheimer's diagnosis from MRI volumes, cognitive scores, and clinical data. Improves an overfitted baseline through better preprocessing and feature selection. | Random Forest: accuracy 80.6% (baseline 50.0%) | Complete |

Classification and regression scores come from held-out validation or test splits, not Kaggle leaderboards.
