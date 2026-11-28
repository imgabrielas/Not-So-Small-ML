# Not So Small ML

A collection of small, end-to-end machine learning projects, each living in its own folder within this single repository.

Companion to [How-To-Make-ML](https://github.com/gabrielaslomiany/How-To-Make-ML), that repo covers general ML concepts and workflow, this one is where those ideas get applied to actual projects (including Kaggle competitions). Keeping every project here instead of in separate repos makes them easier to browse, compare, and maintain.

Each project folder is self-contained: its own notebook(s), data, README, and (where needed) dependencies.

## Projects

| Project                                                   | Description | Status |
|-----------------------------------------------------------|---|---|
| [`Alzheimer Detection/`](Alzheimer%20Detection/README.md) | Classifying Alzheimer's disease diagnosis from MRI volumetric measurements, cognitive scores, and clinical data. Iterative workflow across notebooks, from a baseline Random Forest to feature-selected, tuned models. | Complete |
| [`Smartphone Addiction/`](Smartphone%20Addiction/README.md) | Kaggle Playground Series (S6E8) binary classification competition predicting smartphone addiction from behavioral and demographic features. Sklearn preprocessing pipelines, model comparison (Logistic Regression, Random Forest, XGBoost), hyperparameter tuning. | Complete |
| [`Phishing Websites/`](Phishing%20Websites/README.md) | Binary classification predicting phishing websites from 30 URL/page-derived features (UCI Phishing Websites Data Set). | Ongoing |
| [`Gold Price Prediction/`](Gold%20Price%20Prediction/README.md) | Regression project (Kaggle dataset) predicting gold ETF price from cross-asset market indicators, 2008-2018. | Complete |
| [`Electric Vehicle Purchases/`](Electric%20Vehicle%20Purchases/README.md) | Binary classification for the active Kaggle Playground Series S6E9 competition, predicting EV purchase likelihood from demographic, financial, and lifestyle features. | Ongoing |
| [`Airline Satisfaction/`](Airline%20Satisfaction/README.md) | Kaggle Playground Series (S6E10) binary classification predicting airline passenger satisfaction from demographics, trip details, delays, and service ratings. Baseline comparison of Logistic Regression, Random Forest, and XGBoost (validation ROC-AUC 0.957). | Complete |
| [`Credit Card Fraud/`](Credit%20Card%20Fraud/README.md) | Binary classification detecting fraudulent credit card transactions, with feature engineering (amounts, velocity/time, risk flags, profile) and tuned tree-based models. Side goal: a more object-oriented code structure. | Ongoing |
