# Data Mining Detailed Report

### George Alexandridis - 21404

### Marios Alexiou - 21405

### Evan Markou - 21461

##### \* All authors contributed equally.
#



**Index**
- [Deliverable Content](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Deliverable-Content)
- [First Steps](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#First-Steps)
- [Preprocessing](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Preprocessing)
   - [Data Cleaning](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Data-Cleaning)
      - [Missing Values](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Missing-Values)
      - [Outliers](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Outliers)
   - [Data Transformation](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Data-Transformation)
      - [Normalisation](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Normalisation)
   - [Data Reduction](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Data-Reduction)
      - [Dimensionality Reduction](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Dimensionality-Reduction)
   - [Discretisation](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Discretisation)
- [Classification](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Classification)
   - [Cross-Validation](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Cross-Validation)
   - [Classifiers](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Classifiers)
      - [RandomForestClassifier](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#RandomForestClassifier)
         - [Experiments](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Experiments)
         - [Comments](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Comments)
      - [ExtraTreesClassifier](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#ExtraTreesClassifier)
         - [Experiments](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Experiments-1)
         - [Comments](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Comments-1)
      - [NearestCentroid](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#NearestCentroid)
         - [Experiments](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Experiments-2)
         - [Comments](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Comments-2)
      - [SVMs](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#SVMs)
         - [Experiments](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Experiments-3)
         - [Comments](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Comments-3)
      - [Decision Tree Classifier](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Decision-Tree-Classifier)
         - [Experiments](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Experiments-4)
         - [Comments](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Comments-4)
      - [Gradient Boosting Classifier](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Gradient-Boosting-Classifier)
         - [Experiments](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Experiments-5)
         - [Comments](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Comments-5)
      - [Adaptive Boosting Classifier](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Adaptive-Boosting-Classifier)
         - [Experiments](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Experiments-6)
         - [Comments](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Comments-6)
      - [Bagging Classifier](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Bagging-Classifier)
         - [Experiments](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Experiments-7)
         - [Comments](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Comments-7)
      - [Extreme Gradient Boosting Classifier](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Extreme-Gradient-Boosting-Classifier)
         - [Experiments](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Experiments-8)
         - [Comments](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Comments-8)
   - [Choosing the Best Classifier](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Choosing-the-Best-Classifier)
      - [Extreme Gradient Boosting Classifier](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Extreme-Gradient-Boosting-Classifier-1)
      - [Gradient Boosting Classifier](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Gradient-Boosting-Classifier-1)
- [Bankruptcy Forecasting and Dimensionality Reduction](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Bankruptcy-Forecasting-and-Dimensionality-Reduction)
   - [Forecast](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Forecast)
   - [Dimensionality Reduction](https://github.com/HUADevs/DataMining2017-2018/wiki/Detailed-Report/#Dimensionality-Reduction-1)


## Deliverable Content

 In addition to this text the deliverables contain:

- **preparation.py** -The code we used for Preprocessing.
- **classification.py** - The code that contains the experiments for the classifiers in known data as well as the code for the final predictions in the unknown data.
- **requirements.txt** - The libraries needed for Python.
- **prediction\_final.csv** - Our predictions for unknown data (the CSV format  is [rowid, class] with rowid starting from 1).
- **prediction\_probabilities\_final.csv** - Classified forecasts for companies that are more likely to go bankrupt (the format is of CSV is [rowid, probability bankruptcy] with the rowid numbering starting from 1).

## First Steps

Having read the relevant literature in detail, we tried to understand what kind of data was given to our dataset. The dataset contains data on the financial situation of Polish companies in the industrial sector, and many of them went bankrupt from 2004 onwards. Thus, 64 different companies compiled financial indicators in the EMIS (Emerging Market Information Service) database. These indicators were suitable for performing the single categorization of their own implementation based on the Extreme Gradient Boosting algorithm. Therefore, we had to make appropriate modifications to this dataset and adapt it to our needs.

## Preprocessing

For the pre-processing part, we tried to figure out what techniques would be best for the training data set.  
So we loaded the CSV file (dataset) given to us in python, using the pandas library, and did the following:

### Data Cleaning

#### Missing Values

From the dataset, we noticed that some values were missing and there was a '?' instead. We decided to replace the missing values using the Imputer available at Scikit-Learn. Imputer takes the strategy to replace them as an argument. We have implemented the replacement of the missing values using the most frequent, mean and median values.

We noticed in our experiments that using the substitution strategy with the mean of the values ​​of each attribute is more effective than the other two, so we mainly use it for preprocessing. Of course, the use of the most frequent value was also quite effective.

#### Outliers

 There are some values ​​in the dataset that are outliers. These values ​​may result from incorrect record entries or exceptions for some parameters. These values ​​should be non-existent, as they can sometimes affect the correct categorization. To eliminate these values ​​we used some techniques supported by Scikit-Learn, such as EllipticEnvelope, IsolationForest and LocalOutlierFactor.
 
Eventually, we ended up with IsolationForest as it is quite effective in a dataset with several dimensions like ours. LocalOutlierFactor algorithm is also very effective in many features. Using EllipticEnvelope performs well on data following the Gaussian distribution.

### Data Transformation

#### Normalisation

Wanting our arithmetic values ​​to be coherent and limited to a shorter interval, such as [0,1], we have transformed our arithmetic data with normalisation techniques. The normalisation of numbers helps many categorization algorithms that use distances, such as the K-Nearest Neighbor algorithm.

 We used Scikit-Learn Scalers to perform the normalisation. We tried StandardScaler, MinMaxScaler, MaxAbsScaler and RobustScaler. The normalisation process followed by RobustScaler and StandardScaler is usually for data that has extreme values (outliers). However, MinMaxScaler and MaxAbsScaler suffer if the data has a large deviation. For this reason, since we have already removed the extremes, we first tried MinMaxScaler. MaxAbsScaler would be just as efficient, but its range also includes negative values, which is not supported by some dimensionality algorithms as we will see below.

Finally, we noticed that StandardScaler performed even better than the other two in cases where we did not reduce the dimensions and so we preferred it.

### Data Reduction

#### Dimensionality Reduction

The dataset given to us contains 64 variables, each describing a financial index. We felt that most of them were not relevant to the categorisation that would follow. So in order to make the dataset simpler, we looked for ways to reduce its dimensions. We tried to use the K-Best features (SelectKBest) method by using a different rating value as an argument. More specifically we used SelectKBest with chi2, ANOVA Value and Mutual Information.

In many categorisation algorithms, dimensionality has negatively affected the scores for this and in many experiments, we have avoided using it.

### Discretisation

Finally, wanting to complete preprocessing, we thought of discretising our values ​​to avoid the use of numerical variables in classification. After a search, we came to the conclusion that most Classifiers accept continuous values ​​and undertake to convert the data as they wish.

## Classification

Having prepared our code so that it can be easily adapted to changes in the preprocessing steps, we began testing to train our model. We used metrics such as Accuracy, Precision, Recall and F1 Score (F measure) to evaluate the model.

### Cross-Validation

Wanting to avoid overfitting and come to a safe conclusion all our tests were performed with Cross-validation and more specifically with the k-fold technique. The k-fold essentially breaks the dataset into 'k' sections and selects one for testing and the others for training. This is repeated 'k' times. Therefore the metrics to follow are essentially the average of the k-fold Cross-Validation performances.

### Classifiers
Here are the classifiers we tested for our model. For each classifier, we present our experiments (what we changed in preprocessing as well as the evaluation values ​​derived from cross-validation) and comments on each algorithm. In all our tests we used 10-fold cross-validation. The results are rounded to two decimal places.

#### RandomForestClassifier

##### Experiments

| Preprocessing | Accuracy | Precision | Recall | F1 Score |
| --- | --- | --- | --- | --- |
| Impute=most_frequent <br>Outliers=IsolationForest <br>Normalise=MinMaxScaler <br>Dimensionality Reduction=mutual_info | 0.96 | 0.53 | 0.05 | 0.07 |
| Impute=most_frequent <br>Outliers = IsolationForest <br>Dimensionality Reduction  = mutual\_info | 0.96 | 0.71 | 0.21 | 0.34 |
| Impute=most_frequent <br>Outliers=IsolationForest <br>Normalise=MinMaxScaler | 0.96 | 0.53 | 0.05 | 0.09 |
| Impute=most_frequent <br>Normalise=MinMaxScaler <br>Dimensionality Reduction=mutual_info | 0.96 | 0.42 | 0.06 | 0.10 |
| No | 0.96 | 0.67 | 0.17 | 0.23 |

##### Comments

RandomForestClassifier uses many decision trees in sampled data models. We used the default option with the 10 estimators, that is, 10 decision trees. Precision and accuracy were good with the use of imputer, outlier removal and dimensionality reduction, but the recall and the F measure were disappointing. We also tried to change the classifier parameters such as max_depth and min_samples_leaf to make pruning in the trees without significant differences with previous run scores.

#### ExtraTreesClassifier

##### Experiments

| Preprocessing | Accuracy | Precision | Recall | F1 Score |
| --- | --- | --- | --- | --- |
| Impute=most_frequent <br>Outliers=IsolationForest <br>Normalise=MinMaxScaler <br>Dimensionality Reduction=mutual_info | 0.95 | 0.06 | 0.004 | 0.007 |
| Impute=most_frequent <br>Outliers=IsolationForest <br>Dimensionality Reduction=mutual_info | 0.95 | 0.09 | 0.004 | 0.03 |
| Impute=most_frequent <br>Outliers=IsolationForest <br>Normalise=MinMaxScaler | 0.95 | 0.03 | 0.012 | 0 |
| Impute=most_frequent <br>Normalise=MinMaxScaler <br>Dimensionality Reduction=mutual_info | 0.95 | 0.22 | 0.01 | 0.03 |
| No | 0.95 | 0.12 | 0.01 | 0.01 |

##### Comments

ExtraTreesClassifier follows the same logic as RandomForest but the trees it uses are random (ExtraTrees). Although the two algorithms look alike, the results were much worse than RandomForest, so this algorithm was rejected for our dataset

#### NearestCentroid

##### Experiments

| Preprocessing | Accuracy | Precision | Recall | F1 Score |
| --- | --- | --- | --- | --- |
| Impute=most_frequent <br>Outliers=IsolationForest <br>Normalise=MinMaxScaler <br>Dimensionality Reduction=mutual_info | 0.53 | 0.03 | 0.59 | 0.06 |
| Impute=most_frequent <br>Outliers=IsolationForest <br>Dimensionality Reduction=mutual_info | 0.86 | 0.07 | 0.26 | 0.11 |
| Impute=most_frequent <br>Outliers=IsolationForest <br>Normalise=MinMaxScaler | 0.59 | 0.06 | 0.70 | 0.11 |
| Impute=most_frequent <br>Normalise=MinMaxScaler <br>Dimensionality Reduction=mutual_info | 0.78 | 0.09 | 0.32 | 0.12 |
| No | 0.24 | 0.04 | 0.78 | 0.08 |

##### Comments

At NearestCentroid every class (in this case companies that are bankrupt or non-bankrupt) is represented by a centroid. Therefore test data are categorised based on their distance from the centroid. For metric, we used the Euclidean distance which is the default. The algorithm is not at all efficient for our dataset and our two classes cannot be distinguished from each other. This is also evident from the results of our experiments. All scores were low enough and for this reason, we rejected this categorisation algorithm.

#### SVMs

##### Experiments

| Preprocessing | Accuracy | Precision | Recall | F1 Score | Kernel |
| --- | --- | --- | --- | --- | --- |
| Impute=most_frequent <br>Outliers=IsolationForest <br>Normalise=MinMaxScaler <br>Dimensionality Reduction=mutual_info | 0.57 | 0.04 | 0.72 | 0.09 | rbf |
| Impute=most_frequent <br>Outliers=IsolationForest <br>Dimensionality Reduction=mutual_info | 0.95 | 0 | 0 | 0 | rbf |
| Impute=most_frequent <br>Outliers=IsolationForest <br>Normalise=MinMaxScaler | 0.56 | 0.06 | 0.72 | 0.11 | rbf |
| Impute=most_frequent <br>Normalise=MinMaxScaler <br>Dimensionality Reduction=mutual_info | 0.96 | 0 | 0 | 0 | rbf |
| No | 0.95 | 0 | 0 | 0 | rbf |

##### Comments

We tried three types of Support Vector Machines Classifiers: SVC, nuSVC and linearSVC. The results were very disappointing and we decided not to deal with this particular class of algorithms anymore. The above results are obtained by executing the SVC algorithm.

#### Decision Tree Classifier

##### Experiments

| Preprocessing | Accuracy | Precision | Recall | F1 Score | AUROC |
| --- | --- | --- | --- | --- | --- |
| Impute=mean | 0.97 | 0.66 | 0.51 | 0.57 | 0.78 |
| Impute=mean <br>Outliers=IsolationForest | 0.98 | 0.76 | 0.51 | 0.60 | 0.79 |
| Impute=mean <br>Outliers=IsolationForest <br>Normalise=Standard | 0.98 | 0.75 | 0.55 | 0.63 | 0.82 |

##### Comments

DecisionTreeClassifier builds a single decision tree, which results in data training time being shorter than most classifiers. We used **entropy** as the criterion for the quality of classification(instead of the default Gini measure) since it performs better on this dataset. We set the parameter **min_samples_split** to 40 to avoid overfitting the model. From the results given above, we observe that the algorithm performs best by replacing missing values, removing outliers and normalising the attributes.

#### Gradient Boosting Classifier

##### Experiments

| Preprocessing | Accuracy | Precision | Recall | F1 Score | AUROC |
| --- | --- | --- | --- | --- | --- |
| Impute=mean | 0.98 | 0.87 | 0.58 | 0.69 | 0.95 |
| Impute=mean <br>Outliers=IsolationForest | 0.98 | 0.89 | 0.59 | 0.70 | 0.94 |
| Impute=mean <br>Outliers=IsolationForest <br>Normalise=StandardScaler | 0.98 | 0.91 | 0.58 | 0.71 | 0.95 |

##### Comments

The GradientBoosting algorithm belongs to the same category as RandomForest and ExtraTrees (Ensemble). It consists of many decision trees, but they are not independent of each other (as in RandomForest). An additive model is created in which each step of the current tree tries to reduce the loss function of the previous one. From tests, we have noticed that the algorithm performs better with **deviance loss function**, with **large number of (1000) trees** and **low (0.1) learning rate**,  and in addition, is quite resistant to over-training by many estimators. It also performs better by using weak trees (**max_depth = 3**) due to the low level of interaction between variables. As in previous cases, performance is increased by replacing missing values, removing outliers and normalising.

#### Adaptive Boosting Classifier

##### Experiments

| Preprocessing | Accuracy | Precision | Recall | F1 Score |
| --- | --- | --- | --- | --- |
| Impute=mean <br>Estimators=500 | 0.97 | 0.72 | 0.47 | 0.56 |
| Impute=mean <br>Outliers=IsolationForest <br>Estimators=500 | 0.98 | 0.75 | 0.49 | 0.59 |
| Impute=most_frequent <br>Outliers=IsolationForest <br>Normalise=StandardScaler | 0.97 | 0.73 | 0.49 | 0.58 |

##### Comments

The algorithm used is AdaBoostClassifier. After testing, we concluded that the best combination was with mean imputation, removing the outliers with isolation forest algorithm and using 500 estimators. This algorithm is reportedly an ensemble meta-estimator, which fits a classifier (in this case DecisionTreeClassifier) ​​across the dataset. Then, after seeing the results, it again fits into the dataset with the same classifier, only this time distributing weights to the corresponding leaves of each tree to achieve better results. In our dataset, as shown in the table above, the results are slightly good and are by no means the ideal algorithm to handle our imbalanced dataset.

#### Bagging Classifier

##### Experiments

| Preprocessing | Accuracy | Precision | Recall | F1 Score |
| --- | --- | --- | --- | --- |
| Impute=mean <br>Estimators=10 | 0.98 | 0.87 | 0.50 | 0.61 |
| Impute=mean <br>Outliers=IsolationForest <br>Estimators=10 | 0.98 | 0.88 | 0.51 | 0.63 |
| Impute=mean <br>Estimators=50 | 0.98 | 0.90 | 0.50 | 0.63 |
| Impute=mean <br>Estimators=50 <br>Outliers=IsolationForest | 0.98 | 0.87 | 0.53 | 0.66 |
| Impute=mean <br>Estimators=50 <br>Outliers=IsolationForest <br>Normalise=StandardScaler | 0.98 | 0.88 | 0.51 | 0.64 |

##### Comments

The algorithm used in this experiment is BaggingClassifier. After the above test table, we concluded that the best test is mean imputation, removing outliers with Isolation Forest algorithm and 50 estimators. The BaggingClassifier is also an ensemble meta-estimator, which uses a base estimator (DecisionTreeClassifier) ​​and runs it on random subsets of the original data set. Then, by voting or averaging, it selects the best subsets to represent the entire dataset. Of course, this logic if not handled properly can lead to overfitting. The results were good, but there are other algorithms with even better results.

#### Extreme Gradient Boosting Classifier

##### Experiments

| Preprocessing | Accuracy | Precision | Recall | F1 Score |
| --- | --- | --- | --- | --- |
| Impute=mean <br>Estimators=100 | 0.98 | 0.96 | 0.52 | 0.66 |
| Impute=mean <br>Outliers=IsolationForest <br>Estimators=100 | 0.98 | 0.98 | 0.54 | 0.69 |
| Impute=mean <br>Estimators=200 | 0.98 | 0.95 | 0.54 | 0.68 |
| Impute=mean <br>Estimators=200 <br>Outliers=IsolationForest | 0.98 | 0.98 | 0.55 | 0.70 |
| Impute=mean <br>Estimators=500 <br>Outliers=IsolationForest | 0.98 | 0.94 | 0.59 | 0.72 |
| Impute=mean <br>Estimators=500 <br>Outliers=IsolationForest <br>Normalise=StandardScaler | 0.98 | 0.93 | 0.58 | 0.71 |
| Impute=mean <br>Estimators=1000 | 0.98 | 0.86 | 0.64 | 0.72 |
| Impute=mean <br>Estimators=1000 <br>Outliers=IsolationForest <br>Evaluation Metric=auc | 0.98 | 0.89 | 0.64 | 0.74 |
| Impute=mean <br>Estimators=1000 <br>Outliers=IsolationForest <br>Evaluation Metric=auc <br>Normalise=StandardScaler | 0.98 | 0.89 | 0.65 | 0.75 |

##### Comments

The algorithm we used here is the Extreme Gradient Boosting Classifier. After several tests, listed in the table above, we came up with the best possible algorithm for this dataset. The XGBClassifier, as the function is called, takes several important parameters. Due to the imbalanced dataset given to us, with a ratio ~ = 1:25, we have little data on bankrupt companies. In order to improve data scaling, bankruptcy data, calculated by sum (negative cases) / sum (positive cases), had to be given greater weight. Experiments showed that XGBClassifier is the most ideal classification algorithm. With features like mean imputation, removing outliers with Isolation Forest algorithm and normalising data with StandardScaler, we had the best F1-scores & AUC scores. Another important factor in improving classification in this algorithm is to change the evaluation metric from log loss to AUC. We did this due to the imbalanced dataset because after research we concluded that using such a metric yields better results.

### Choosing the Best Classifier

#### Extreme Gradient Boosting Classifier

After testing the unknown data, it was observed that the originally selected EXGB model with the above parameters did not meet as expected. Thus, the parameters used previously had to be modified. For the best selection of parameters based on the roc AUC score, the GridSearch method was used. This method extensively tests the full range of parameters given for all parameter combinations (using cross-validation). Returns the optimal value for each parameter as a result. Through this, we came to the following values:

| **Parameters** | **Values** |
| --- | --- |
| learning_rate | 0.1 |
| n_estimators | 1000 |
| max_depth | 4 |
| min_child_weight | 6 |
| gamma | 0 |
| subsample | 0.8 |
| colsample_bytree | 0.8 |
| reg_alpha | 0.005 |
| objective | 'binary:logistic' |
| scale_pos_weight | 1 |
| seed | 26 |

With the above new values, ​​the f1 score dropped in regards to 0.75 where it was the best it had found. Of course, in the unknown data, in theory, it goes much better because of the generalisation of the model mainly to scale_pos_weight where the attempt to create a balanced dataset through weights has been proven wrong. In addition, plots were used to analyse the error rate & roc AUC score, between the train & test data in order to find the best estimators or to use early_stopping_rounds as it did. After the following two plots, early_stopping_rounds got 142 as the best for EXGB.

 ![XGBoost Classification Error](https://drive.google.com/uc?id=1RkBpu6CjFRQp4bZH5Cb4xmKXnve2PqSq) ![XGBoostAUC](https://drive.google.com/uc?id=1LYognUlMfC-KAuzXWY_oIrZ5sfEXH7jD)

Changing the parameters also seems that the Gradient Boosting algorithm also performed much better than the EXGB in the unknown data (in training, both algorithms had similar f1-scores with no significant differences). We verified that GB is better, through predictive probability, and found that GB finds bankruptcies more secure than EXGB.

#### Gradient Boosting Classifier

To optimize the values ​​of the Gradient Boosting Classifier parameters we used the GridSearch method here. In the case of our dataset the best values ​​are:

| **Parameters** | **Values** |
| --- | --- |
| learning_rate | 0.1 |
| min_samples_split | 50 |
| min_samples_leaf | 25 |
| max_depth | 4 |
| max_features | 15 |
| subsample | 0.9 |
| n_estimators | 140 |

These parameters show that the model scores are reduced in the training dataset (f1 ~= 0.66), but the model becomes more generalised for use in the unknown dataset.

In the search for the most likely companies to go bankrupt, we found, as mentioned earlier, that this estimator has higher confidence rates for bankrupt companies (~0.98 in 50th company) than EXGB (~0.95 in 50th company).

## Bankruptcy Forecasting and Dimensionality Reduction

### Forecast

We used the estimator method to predict the probability that each business would belong to the bankrupt (predict_proba (x)) class, by ranking the results in descending order. For prediction, we used our best algorithm for unknown data, Gradient Boosting.

### Dimensionality Reduction

We were asked to find a subset of the best features and use them with our most efficient classifier. We had already tried such processes in the pre-processing we did in our known data. The way we did the reduction has been mentioned in the pre-processing section. It was also clear from the scores in the classifiers we used that the reduction in attributes did not help at all and caused a large drop in scores. So we decided not to use it. This fall is most likely due to the fact that the traits because they are financial ratios, have large correlations (in the form of fractions or figures).

In the case of GB, the 10 most important features according to the SelectKBest algorithm with mutual_info_classif strategy (which proved to be the most efficient) are:

 ['X11', 'X12',  'X16', 'X23', 'X24', 'X26', 'X27', 'X41', 'X42', 'X55']

The results we got with the selection of the 10 most important features are:

| Accuracy | Precision | Recall | F1 Score | ROC AUC |
| --- | --- | --- | --- | --- |
| 0.97 | 0.87 | 0.51 | 0.64 | 0.90 |

However, the performance of the model increases with the use of all the features. The results are shown below:

| Accuracy | Precision | Recall | F1 Score | ROC AUC |
| --- | --- | --- | --- | --- |
| 0.98 | 0.93 | 0.52 | 0.66 | 0.94 |

**End of Report**

