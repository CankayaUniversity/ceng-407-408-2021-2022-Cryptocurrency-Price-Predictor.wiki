# Abstract
The aim of Cryptocurrency Price Predictor project is to design an application which can predict cryptocurrency prices for popular coins such as Bitcoin (BTC), Ethereum (ETH) etc. using machine learning algorithms. Different machine learning algorithms and hybrid models will be studied to develop an accurate prediction algorithm. After an evaluation of traditional methodologies used to forecast financial times series and how the cryptocurrency market reacts to the application of these methods, a mobile and/or a web application will be developed to provide prediction information by means of data visualization. Application user will be able to see the time-based price prediction graph of a selected cryptocurrency as well as the prediction’s accuracy. As a result, this project aims to yield a cryptocurrency price predictor application which can help users make more informed decisions concerning the market.

Key Words: Cryptocurrency, Bitcoin, Ethereum, Machine Learning
# Introduction
In 2021, the cryptocurrency market is worth over 3 trillion dollars with around 6000 different types of crypto coins. Ever since the first decentralized cryptocurrency, Bitcoin, emerged in 2009 the cryptocurrency market had an extremely volatile but nonetheless increasing growth. First transaction with a cryptocurrency was swapping two pizzas for 10000 Bitcoins which is now worth more than 100 million dollars. People did not really think that an invention such as this would have such magnitude in the world of economy.
 
Prediction of stock prices to maximize investment return holds an important place in finance. There are different discussions on the matter whether or not price prediction is possible. Behavioral Finance, which is a newly emerging Economics subfield state that it is possible to predict prices based on the study of the influence of psychology on the behavior of investors. Indeed, new research emerge everyday about price prediction and forecasting. Machine learning algorithms are able to detect patterns with generalization power thus, they can be used in cryptocurrency price prediction with varying algorithms. Some of these algorithms are Recurrent Neural Network (RNN), MultiLayer Perceptron (MLP), Bayesian Regression, Random Forest, Long Short-Term Memory (LSTM) and its extension Gated Recurrent Unit (GRU), Hidden Markov Model (HMM) each having different advantages and disadvantages when it comes to price prediction in a volatile market.

In this project, aforementioned machine learning algorithms will be tested  and compared using Coinmarketcap and Kaggle Cryptocurrency datasets using libraries such as Scikit-learn, Tensorflow and Keras. Ensamble methods, which is a machine learning technique that aims to utilize numerous base models to obtain an optimal prediction model, will also be studied. After determining their advantages and disadvantages in a volatile market such as the cryptocurrency market, an application will be developed using Flutter and React.js tools which have powerful data visualization capabilities. This mobile and/or web application will allow user to see cryptocurrency price predictions and estimated prediction accuracy. Proposed methods and system will be tested using evaluation methods such as precision parameter, confusion matrix, autocorrelation function, augmented Dickey-Fuller test for machine learning algorithms and usability testing methods for the developed application. As a result, proposed system will help users make more informed decisions concerning the volatile cryptocurrency market.

# Related Work
## Machine Learning Models Comparison for Bitcoin Price Prediction
This research paper [1] propose to discover the most efficient and highest accuracy model to predict Bitcoin prices from various machine learning algorithms. Datasets used are from 1-minute interval trading data on the Bitcoin exchange website named “Bitstamp”. The results show that learning based regression models: GRU and LSTM give the better result than Theil-Sen regression and Huber regression. GRU give the best results of MSE at 0.00002 and R2 at 0.992 or 99.2%. (Where Mean Squared Error (MSE) and R-Square (R2) are two of the most common metrics used to measure accuracy for continuous variables.) Whereas the calculated time that Huber regression use is much less than LSTM and GRU.

## Deep Neural Networks for Cryptocurrencies Price Prediction
This thesis [2] presents how neural networks, especially LSTM, are useful tools for trend predictions with high prediction accuracy. After explaining basics of recurrent neural networks as a nonlinear method for sequence learning, MLP, RNN, LSTM architectures and the deep learning methodology, the authors tune different hyper-parameters of the model with the trial-and-error methodology in order to obtain best prediction results. It is strongly emphasized that hyper-parameter tuning always improves the prediction accuracy of the model for all models. Overall, the topics covered in this paper guides our project greatly in the stage of literature review.

## Forecasting Bitcoin Prices
This thesis [3] presents the accuracy performance comparison of two Bitcoin price prediction algorithms namely as ARIMA and LSTM forecasts for a daily time-series of bitcoin prices. The author states that LSTM predictions have better precision with respect to the ARIMA model.

# Proposed System
The Cryptocurrency Price Predictor project will consist of two parts. The first part will be responsible predicting the cryptocurrency prices using machine learning, based on the dataset. The second part will be responsible for providing prediction information by means of data visualization on an application.
## Dataset
The primary dataset consists of the price of Bitcoin sampled for the time period of Jan 2012 to December March 2021, with minute-to-minute updates of OHLC (Open, High, Low, Close), Volume in BTC and indicated currency, and weighted bitcoin price. The dataset is provided in .csv format.
## Cryptocurrency Price Prediction
This section covers the models, tools and frameworks which will be used for predicting cryptocurrency prices.
### Recurrent Neural Network (RNN)
RNN is a neural network algorithm suitable for time series modeling. Normally it keeps details of state in a hidden state. The previously hidden state is used to calculate the current state and use the current hidden state to calculate the next state. RNN is suitable for sequence data or series time data, but it has a problem with long-term dependency data which cause vanishing gradient.
### Long Short-Term Memory (LSTM)
LSTM is similar to RNN, with the distinction that RNN are supersets of MLP and LSTM are supersets of recurrently connected subnets also known as memory blocks. LSTM networks remember information for long periods of time to avoid the long-term dependency problem therefore they are the most used  neural network model for sequence learning. The cell state and hidden state collect and send data to be processed in the next state where input-output and forget gates pass the data depending on priority.

### Gated Recurrent Unit (GRU)
Gated Recurrent Unit (GRU) is a model which is developed from LSTM. By adjusting gates in LSTM to reset and update gates GRU achieves a less complex structure compared to LSTM. The reset gate is dictates the amount of previous state data that will be used with current input data and an the update gate dictates the amount of information which will be collected from the previous state.

### Hidden Markov Models (HMM)
Hidden Markov Models (HMM) generate a sequence of observations using a sequence of internal hidden state. HMM are most commonly used to model time series data. This model is most commonly used in biological series but they can find applications in forecasting cryptocurrency prices as well. [3]

### Tools and Frameworks
For this project, we decided to use the Python programming language for implementing machine learning algorithms. For the machine learning framework, we will use scikit-learn and/or Tensorflow.
## Cryptocurrency Price Predictor Application
### Tools and Frameworks
### Visualization
 We're working on a project called "Cryptocurrency Price Predictor" to create an app that can forecast cryptocurrency values. The user will have access to a time-based forecast of the price of a chosen cryptocurrency thanks to an accurate forecasting system. We utilize Data Visualization to help people understand the data more clearly. Complex data is made more accessible, intelligible, and usable through data visualization. Users will be able to compare and comprehend the accuracy of the forecasts by looking at the cryptocurrency's time-based price prediction graph. With colors and lines, we want to make it easy for the user to make judgments. Our objective is to provide consumers with information that is both clear and efficient. The user will be able to simply track the graphical currency of the selected cryptocurrency in this manner. As a result, users will be able to use a bitcoin price estimator tool more effectively, allowing them to make more educated market judgments.

 For data visualization, we will utilize the Recat.js package.React.js is an open-source javascript library that is simple to use. React and React-Native may also be used to create mobile apps.React.js is a multi-purpose library. It saves time, it's a fantasy mobile app, it's high, and it's unemployed. It is faster and has a more current user base. This is how we decided on this library for data visualization.

# References
[1] Phaladisailoed, T., & Numnonda, T. (2018, July). Machine learning models comparison for bitcoin price prediction. In 2018 10th International Conference on Information Technology and Electrical Engineering (ICITEE) (pp. 506-511). IEEE.

[2] Spilak, Bruno. (2018). Deep Neural Networks for Cryptocurrencies Price prediction. 

[3] FORECASTING BITCOIN PRICES, João Filipe Batista Mendes. FORECASTING BITCOIN PRICES. Repositório do ISCTE-IUL. https://repositorio.iscte-iul.pt/bitstream/10071/19724/1/Master_Joao_Batista_Mendes.pdf