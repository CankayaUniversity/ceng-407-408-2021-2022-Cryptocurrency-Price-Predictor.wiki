# Results and Discussions

"Cryptocurrency Price Change Predictor" project’s aim was to design an application which can predict increase and decrease of cryptocurrency by using candlestick, technical indicators and machine learning algorithms by implementing a sliding window approach for training phase of machine learning models.

Main performance metric is decided as accuracy which is a common evaluation metric in classification problems such as this. Secondary performance metric is time and it is selected as under 15 minutes for this project. Several design scenarios were explored to observe the effects of parameter change and achieve the highest possible accuracy. 

Three main parameters that have great effect on the results are the feature selection, type of classification algorithm and the size of the sliding window. Types of classification algorithms were selected using Python’s machine learning library ‘Pycaret’. Using only candlestick data and np sliding window approach Pycaret showed that AdaBoost, XGBoost and SVM had the highest potential. Feature selection is considered under two main cases as using only candlestick data (Open, High, Low, and Close - OHLC for short) or using both candlestick data and momentum indicators. Momentum technical indicators show the movement of price over time and how strong those movements are. For this project Exponential Moving Average (EMA), Simple Moving Average and trend strength indicator (ADX) momentum technical indicators are selected as additional features. After determining classification algorithm and feature selection sets sliding window values were determined. Sliding window method is used to give a sense of time, more specifically by consecutively feeding data in intervals called Windows it is aim to mimic time series. To observe the effect of changing window size, sizes 5-10-15-20-50-100-200 were tested in combination with feature and classification algorithm sets. Results obtained are given in the tables below for each of the classification algorithms respectively.
## SVM Accuracy Results

| Window Size  | OHLC | OHLC + Momentum Indicators |
| ------------- | ------------- | ------------- |
| 5  | 52% | 54% |
| 10  | 49% | 51% | 
| 15  | 48% | 50% | 
| 20  | 51% | 53% | 
| 50  | 52% | 55% | 
| 100  | 54% | 56% |
| 200  | 55% | 57% |

Fig.1 Support Vector Machine Results

## XGBoost Accuracy Results

| Window Size  | OHLC | OHLC + Momentum Indicators |
| ------------- | ------------- | ------------- |
| 5  | 54% | 55% |
| 10  | 51% | 55% | 
| 15  | 50% | 54% | 
| 20  | 53% | 56% | 
| 50  | 55% | 58% | 
| 100  | 56% | 60% |
| 200  | 57% | 62% |

Fig.2 Extreme Gradient Boosting Results

## AdaBoost Accuracy Results

| Window Size  | OHLC | OHLC + Momentum Indicators |
| ------------- | ------------- | ------------- |
| 5  | 53% | 55% |
| 10  | 54% | 57% | 
| 15  | 57% | 59% | 
| 20  | 58% | 61% | 
| ** 50 ** | 62% | **64% ** | 
| 100  | 61% | 63% |
| 200  | 62% | 64% |

Fig.3 Extreme Gradient Boosting Results


As it can be seen from the figures Momentum Indicators and increasing window size increased the average accuracy by %2 each across all three classification algorithms. Considering the nature of the challenge and literature review on the subject, it is seen that any accuracy over %50 is acceptable whereas accuracy values nearing or exceeding 60% are considered to be successful.  AdaBoost performed best with window size 50, although similar accuracy performance was obtained at window size 200 it is observed that smaller window size yields the same accuracy and runs faster. Due to this tie using the secondary performance metric Adaboost of window size 50 with OHLC and Momentum Indicators is selected to generate price increase/decrease predictions in the CryptoCast application.
