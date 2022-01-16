# 1. Introduction
## 1.1. Purpose
The purpose of this document is to describe the application which is called CryptoCast. This application aims to provide time series forecasting for a selected cryptocurrency. This application has been prepared for users who want to get information about predicted future prices of cryptocoins. The user will be able to register and build profile in which they can track multiple types of cryptocoins. 
## 1.2. Scope
This software system will be a Cryptocurrency Price Predictor System for potential investors who may gain insight on a future price of a selected cryptocurrency generated using machine learning algorithms. This system will be designed to try and maximize the return on investment (ROI) by providing a platform which has enhanced visualization services. 
The platform will be implemented on a web application and a native android application to predict cryptocoin prices using time series forecasting algorithms namely as Recurrent Neural Network (RNN), Long Short-Term Memory (LSTM), Gated Recurrent Unit (GRU), and Hidden Markov Models (HMM).
# 2. General Description
## 2.1. Glossary
| Term | Definition |
| --- | --- |
| API | Application Programming Interface |
| CUDA | Compute Unified Device Architecture |
| GPU | Graphics Processing Unit |
| HTML | Hypertext Markup Language |
| IEEE | Institute of Electrical and Electronics Engineers |
| ML | Machine Learning |
| OS | Operating System |
| REST | Representational State Transfer |
| SQL | Structured Query Language |

## 2.2. User Characteristic
### 2.2.1 Users
Users must have a browser installed on their personal computer (PC) or another smart device with a browser in order to utilize the Cryptocurrency Price Predictor platform as a web application. The application must be mobile-friendly. It must be able to connect to devices running the Android or iOS operating systems in order to do so. In order to utilize the applications, users must have internet connectivity and other essential gadgets. The ability to use a web browser is required of all users.
### 2.2.2 Admin
The administrator must have a browser on a personal computer (PC) or another smart device with a browser to use the Cryptocurrency Price Predictor platform as a web application. The program should be accessible via a mobile device for administrators. It must be able to connect to devices running on the Android or iOS operating systems in order to accomplish this. The administrator must have internet connectivity as well as the other devices needed to run the applications. A web browser is required of the administrator.
## 2.3. Product Perspective
The app will use a web-based app or/and an iOS mobile app, and an Android mobile app. The application runs in the latest version of Chrome or Firefox browser on Windows, Linux, and Mac. In addition, access will be provided from mobile devices. So, it will be compatible with iOS and Androids. These applications will connect to a REST API built with .NET Core to store and retrieve data from a Microsoft SQL database.
# 3. Overview
This document obeys the requirements stated in IEEE Std 1016-2009, IEEE Recommended Practice for Software Requirements Specifications.
# 4. Interface Requirements
## 4.1. User Interface
There will be two different user interfaces for different types of users. The types are the administrator and standard user.

In standard user interface type, the user will be able to see the value movements of the cryptocurrency they want. Users can manage their subscriptions and create new subscriptions. He/She will be able to determine the time range of crypto currency movements. Users will be able to compare cryptocurrency charts and add various metrics. Also users will be able to set alarms and reminders for the values of the cryptocurrencies it subscribes to.

Users with admin authority can only see the membership information of standard users in the interface that is specific to admin authority. Admins can also update the subscription fees for cryptocurrencies. Admins can stop predictions and subscriptions of any cryptocurrency when there is a problem. Admins can also prepare and publish announcements.

## 4.2. Hardware Interfaces
Users do not need high hardware to run this program, because all predict operations will be done by the server and the application. Users only need a hardware that can connect to the internet.

For the server and application, a CUDA capable GPU is needed to make predictions as quickly as possible.

## 4.3. Software Interfaces
### 4.3.1. Server Side
The background data must be updated and quickly obtained from a provider and given to the model. The results of the model should be graphed together with the visualization tool and reflected in the application.

### 4.3.2. Client Side
The web and mobile application developed will be accessible over any browsers that run on any OS, supporting at least HTML version 5 and having Java enabled.

## 4.4. Communication Interface
The default communication protocol for data transmission between server and the client is Transmission Control Protocol/ Internet Protocol (TCP/IP). At the upper-level HyperText Transfer Protocol (HTTP, default port=80) will be used for communication between the web server and client.
# 5. Functional Requirements
## 5.1. Main Page
The first page will welcome the user to the application and display widgets for the most popular cryptocoin price values and predicted price values within an hour, day and week. 
## 5.2. Login Page
The login page should provide two text fields, one for username and one for password. In the case of mismatch between username and password system should notify the user. Users that have not yet registered cannot log in. They must use register page to create an account for the application. If the user forgot their password, they should use forgot password button which redirects to password reset page.
## 5.3. Register Page
The user registers to the system by filling the required information which is designated as email address, username, and password. After entering this information, the user clicks the register button to continue to the application.
## 5.4. Password Reset Page
In this page the user will enter their registered email. Then they the system will send a password reset email link which will direct to this change password page.
## 5.5. Change Password Page
This page can be accessed from password reset email link. The page provides two text fields, one for new password and one for verifying the new password. After changing the password, the user can activate their account with the new password.
## 5.6. Coin Summary Page
This page uses visualization tools to provide time versus predicted price graph of selected cryptocoin. The time axis of the graph can be selected to display prediction values ranging between 1 hour and 1 month. Actual price and previously predicted price may be displayed as an overlay graph to inform the user about the prediction accuracy. 
## 5.7. Coin Discussion Page
This page allows registered users create threads about specified cryptocoin and which the users can share their comments and insights. The comments may be upvoted/downvoted or replied. Highest upvoted comments will be displayed at the top of the thread.
## 5.8. Profile Page
The profile page will display account information such as name and e-mail. In addition to this user can create and manage collections which contains their favorite/selected cryptocoins. 

