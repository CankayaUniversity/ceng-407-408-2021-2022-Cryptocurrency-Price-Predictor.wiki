# Table of Contents

# Introduction
## Purpose
The purpose of this document is to describe the application which is called CryptoCast. This application aims to provide time series forecasting for a selected cryptocurrency. This application has been prepared for users who want to get information about predicted future prices of cryptocoins. The user will be able to register and build profile in which they can track multiple types of cryptocoins. 
## Scope
This software system will be a Cryptocurrency Price Predictor System for potential investors who may gain insight on a future price of a selected cryptocurrency generated using machine learning algorithms. This system will be designed to try and maximize the return on investment (ROI) by providing a platform which has enhanced visualization services. 
The platform will be implemented on a web application and a native android application to predict cryptocoin prices using time series forecasting algorithms namely as Recurrent Neural Network (RNN), Long Short-Term Memory (LSTM), Gated Recurrent Unit (GRU), and Hidden Markov Models (HMM).
# Overview
This document obeys the requirements stated in IEEE Std 1016-2009, IEEE Recommended Practice for Software Requirements Specifications.
# Functional Requirements
## Main Page
The first page will welcome the user to the application and display widgets for the most popular cryptocoin price values and predicted price values within an hour, day and week. 
## Login Page
The login page should provide two text fields, one for username and one for password. In the case of mismatch between username and password system should notify the user. Users that have not yet registered cannot log in. They must use register page to create an account for the application. If the user forgot their password, they should use forgot password button which redirects to password reset page.
## Register Page
In this page, the user can register by filling the required information which are email address, username, and password. After filling in the required information, the user can continue and register to the application.
Password Reset Page
In this page the user will enter their registered email. Then they the system will send a password reset email link which will direct to this change password page.
## Change Password Page
This page can be accessed from password reset email link. The page provides two text fields, one for new password and one for verifying the new password. After changing the password, the user can activate their account with the new password.
## Coin Summary Page
This page uses visualization tools to provide time versus predicted price graph of selected cryptocoin. The time axis of the graph can be selected to display prediction values ranging between 1 hour and 1 month. Actual price and previously predicted price may be displayed as an overlay graph to inform the user about the prediction accuracy. 
## Coin Discussion Page
This page allows registered users create threads about specified cryptocoin and which the users can share their comments and insights. The comments may be upvoted/downvoted or replied. Highest upvoted comments will be displayed at the top of the thread.
## Profile Page
The profile page will display account information such as name and e-mail. In addition to this user can create and manage collections which contains their favorite/selected cryptocoins. 
