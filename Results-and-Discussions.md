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