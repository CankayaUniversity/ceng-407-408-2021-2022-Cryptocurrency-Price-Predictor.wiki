# Abstract
The aim of Cryptocurrency Price Predictor project is to design an application which can predict cryptocurrency prices for popular coin namely as Bitcoin (BTC). using machine learning algorithms. Different machine learning algorithms and hybrid models will be studied to develop an accurate prediction algorithm. After an evaluation of traditional methodologies used to forecast financial times series and how the cryptocurrency market reacts to the application of these methods, a mobile and/or a web application will be developed to provide prediction information by means of data visualization. Application user will be able to see the time-based price prediction graph of a selected cryptocurrency as well as the prediction’s accuracy. As a result, this project aims to yield a cryptocurrency price predictor application which can help users make more informed decisions concerning the market.

Key Words: Cryptocurrency, Bitcoin, Technical Indicators, Machine Learning
# Introduction
In 2021, the cryptocurrency market is worth over 3 trillion dollars with around 6000 different types of crypto coins. Ever since the first decentralized cryptocurrency, Bitcoin, emerged in 2009 the cryptocurrency market had an extremely volatile but nonetheless increasing growth. First transaction with a cryptocurrency was swapping two pizzas for 10000 Bitcoins which is now worth more than 100 million dollars. People did not really think that an invention such as this would have such magnitude in the world of economy.
 
Prediction of stock prices to maximize investment return holds an important place in finance. There are different discussions on the matter whether or not price prediction is possible. Behavioral Finance, which is a newly emerging Economics subfield state that it is possible to predict prices based on the study of the influence of psychology on the behavior of investors. Indeed, new research emerge everyday about price prediction and forecasting. Machine learning algorithms are able to detect patterns with generalization power thus, they can be used in cryptocurrency price prediction with varying algorithms. Some of these algorithms are Recurrent Neural Network (RNN), MultiLayer Perceptron (MLP), Bayesian Regression, Random Forest, Long Short-Term Memory (LSTM) and its extension Gated Recurrent Unit (GRU), Hidden Markov Model (HMM) each having different advantages and disadvantages when it comes to price prediction in a volatile market.

In this project, a novel approach will be taken to predict Bitcoin price change directions. Different machine learning algorithms such as decision trees, support vector machines, xgboost and adaboost will be tested  and compared using Yahoo Finance and Kaggle Cryptocurrency datasets using libraries such as Scikit-learn and Talib. Candlestick and technical indicator data of Bitcoin obtained from Kaggle and YahooFinance will be used as features and shall be traversed in a window format where each window shall provide predictions on following days' increase/decrease status. After determining their advantages and disadvantages in a volatile market such as the cryptocurrency market, an application will be developed using Flutter and React.js tools which have powerful data visualization capabilities. This mobile and/or web application will allow user to see cryptocurrency price predictions and estimated prediction accuracy. Proposed methods and system will be tested using evaluation methods such as precision parameter, confusion matrix for machine learning algorithms and usability testing methods for the developed application. As a result, proposed system will help users make more informed decisions concerning the volatile cryptocurrency market.

# Related Work
## Predicting Price Changes in Ethereum
This research paper [1] compares different machine learning models such as Recurrent Neural Network, Naive Bayes, Support Vector Machines, Random Forest and ARIMA to find the most efficient and highest accuracy model which predicts Bitcoin price changes. Research concludes that all methods achieved above 50% accuracy whereas Auto Regressive Integrated Moving Average (ARIMA) model showed best performance which is related to its suitability to time-series data.

## Machine Learning Models Comparison for Bitcoin Price Prediction
This research paper [2] compares different machine learning models such as LSTM, Theil-Sen Regression, Huber Regression and GRU to find the most efficient and highest accuracy model which predicts Bitcoin prices. 1-minute interval data from Bitcoin exchange website “Bitstamp” are used as datasets. As a result, it has been shown that GRU and LSTM outperform Theil-Sen and Huber regressions where GRU is best in terms of accuracy but it is very slow. The authors also make it a point to explain that selected features may not be enough to give an accurate price prediction since Cryptocurrency market is affected greatly by various external factors such as politics and social media. In conclusion, this research narrowed the scope of this project in terms of machine learning algorithms used and it made an important point about proper feature selection.

## Deep Neural Networks for Cryptocurrencies Price Prediction
This thesis [3] presents how neural networks, especially LSTM, are useful tools for trend predictions with high prediction accuracy. After explaining basics of recurrent neural networks as a nonlinear method for sequence learning, MLP, RNN, LSTM architectures and the deep learning methodology, the authors tune different hyper-parameters of the model with the trial-and-error methodology in order to obtain best prediction results. It is strongly emphasized that hyper-parameter tuning always improves the prediction accuracy of the model for all models. Overall, the topics covered in this paper guides our project greatly in the stage of literature review.

## Forecasting Bitcoin Prices
This thesis [4] presents the accuracy performance comparison of two Bitcoin price prediction algorithms namely as ARIMA and LSTM forecasts for a daily time-series of bitcoin prices. The author states that LSTM predictions have better precision with respect to the ARIMA model.

# Proposed System
The Cryptocurrency Price Predictor project will consist of two parts. The first part will be responsible predicting the cryptocurrency prices using machine learning, based on the dataset. The second part will be responsible for providing prediction information by means of data visualization on an application.
## Dataset
The primary dataset consists of the price of Bitcoin sampled for the time period of Jan 2012 to December March 2021, with minute-to-minute updates of OHLC (Open, High, Low, Close), Volume in BTC and indicated currency, and weighted bitcoin price. The dataset is provided in .csv format.
## Cryptocurrency Price Prediction
This section covers the models, tools and frameworks which will be used for predicting cryptocurrency prices.
### Recurrent Neural Network (RNN)
RNN algorithm is categorized under neural network algorithms and it is best suited for time series modeling. RNN algorithm works by keeping the state details hidden. At each state, previously hidden state is used to calculate the current state. RNN works well with time series or sequence data. On the other hand, it is problematic with long-term dependency data which it causes the vanishing gradient.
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

### Flutter
Flutter is a cross-platform framework aimed at creating high-performance mobile apps. Google released Flutter to the public in 2016. Flutter apps are not only compatible with Android and iOS, but Fuschia, Google's next-generation operating system, has chosen Flutter as its application-level framework.Flutter is unlike anything other. Flutter draws every view component using its own high-performance rendering engine, rather than using web views or depending on the device's OEM widgets. Because of this, it is possible to create apps that are as high-performance as native programs[4]. The engine's C/C++ code is built with the NDK for Android and LLVM for iOS, respectively, and any Dart code is AOT-converted into native code during compilation. Flutter allows for stateful hot-reloading while developing, which is a key aspect in shortening the development time. Stateful hot-reload is achieved by injecting new source code into the running Dart VM without affecting the application's inner structure, preserving all transitions and actions.

### Dart
Dart is used to write all apps in Flutter. Dart is a Google-developed and-maintained programming language. It's frequently used at Google, and it's been shown to be capable of developing large web applications like AdWords.Dart was created to be a replacement for and successor to JavaScript. As a result, it incorporates the majority of the essential features of JavaScript's next standard (ES7), such as the keywords "async" and "await." Dart, on the other hand, features a Java-like syntax to appeal to those who are unfamiliar with JavaScript. The view tree in the Flutter application is refreshed on every new frame, similar to other systems that use reactive views. This action has the disadvantage of causing the creation of a large number of objects that may only exist for one frame. With the aid of "Generational Garbage Collection," Dart, as a contemporary programming language, is optimized to handle this issue in memory.[5]

### Widget
In a Flutter application, widgets are the most significant components. Because users see and feel widgets immediately, they must be appealing and sensible. Widgets not only control and influence how views operate, but they also manage and respond to user input. As a result, Widgets must execute quickly, including rendering and animating. Rather of leveraging OEM widgets, like React Native does, the Flutter team opts to create their own. As a result, Flutter, as a platform, has control over when and how widgets are rendered. Flutter, in a sense, shifts the widgets and renderer from the system to the application, making them more flexible and expandable [6]. However, including the widgets and renderer within the program increases its size.

# References
[1] Phaladisailoed, T., & Numnonda, T. (2018, July). Machine learning models comparison for bitcoin price prediction. In 2018 10th International Conference on Information Technology and Electrical Engineering (ICITEE) (pp. 506-511). IEEE.

[2] Spilak, Bruno. (2018). Deep Neural Networks for Cryptocurrencies Price prediction. 

[3] FORECASTING BITCOIN PRICES, João Filipe Batista Mendes. FORECASTING BITCOIN PRICES. Repositório do ISCTE-IUL. https://repositorio.iscte-iul.pt/bitstream/10071/19724/1/Master_Joao_Batista_Mendes.pdf

[4] Flutter FAQ 
URL:https://github.com/hemanthrajv/fludex 
Accessed March 03, 2018

[5] Allocation Profile 
URL:https://dart-lang.github.io/observatory/allocation-profile.html
Accessed September 03, 2017

[6] What’s Revolutionary about Flutter
URL:https://hackernoon.com/whats-revolutionary-about-flutter-946915b09514
Accessed September 03, 2017
