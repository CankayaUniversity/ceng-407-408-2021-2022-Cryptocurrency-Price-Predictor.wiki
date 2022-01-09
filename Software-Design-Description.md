# 1. Introduction
## Purpose
The purpose of this document is to describe the Cryptocurrency Price Predictor System application which is named “CryptoCast”. Main purpose of this application is to provide time series forecasting for a selected cryptocurrency. Therefore, “CryptoCast” application is developed for users who want to get predicted price information about of cryptocoins. The user will also be able to register and build profile in which they can track multiple types of cryptocoins and discuss topics based on the current cryptocoin market.

## Scope
The scope of this document is to provide in-depth details about the essential components of the Cryptocurrency Price Predictor System. This documents consists of Cryptocurrency Price Predictor System design principles and its specifications, application functionalities and meanings. This document will adhere to definitions declared in SRS document.

## Glossary
| Term | Definition |
| --- | --- |
| ROI | Return On Investment |
| RNN | Recurrent Neural Network |
| LSTM | Long Short-Term Memory |
| GRU | Gated Recurrent Unit |
| HMM | Hidden Markov Models |
| GUI | Graphical User Interface |
| API | Application Programming Interface |
| CUDA | Compute Unified Device Architecture |
| GPU | Graphics Processing Unit |
| HTML | Hypertext Markup Language |
| IEEE | Institute of Electrical and Electronics Engineers |
| ML | Machine Learning |
| OS | Operating System |
| REST | Representational State Transfer |
| SQL | Structured Query Language |

## Overview
* “Design Considerations” section covers the tools used for this project and explains the motive behind their selection.
* “Architecture” section presents software and hardware architecture diagrams which describes the project.
* “System Interfaces” section gives information about the database and application framework. 
* “User Interface Design” section presents figures and comments about GUI design used in the project.
* “Process Design” section explains use cases and sequence diagrams for each type of user.
* “Database Design” section presents an ER diagram of the database and table of field explanations which gives a more detailed information about the database relations used in this project. 


# 2. System Overview



# 5. User Interface Design
Cryptocurrency Price Predictor System is a mobile-based cryptocurrency price prediction system which serves three different types of user. These users are Guest, Registered User and Admin. Based on these user types, system will include seven different interfaces:
•	“Main Page” interface consisting of price prediction data display for Guest and Registered Users to see.
•	“Login Page” interface consisting of username and password fields which Registered Users use to access their personalized profiles. 
•	“Register Page” interface consisting of email address, username, and password fields which allow Guest users to become Registered Users.
•	“Change Password Page” interface consisting of verification code and new password fields which allow Registered Users to change their existing password.
•	“Coin Summary Page” interface consisting of visualization tools to display personalized time versus predicted price graph of selected cryptocurrencies for only Registered Users to see.
•	“Coin Discussion Page” interface consisting of create threads and view threads sections which allow only Registered Users to share their comments and insights about a specific cryptocurrency.
•	“Profile Page” interface consisting of name, email and collections sections for only Registered Users to see. 
