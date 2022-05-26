# 1. Introduction
## 1.1. Version Control
| Version Number | Description of Changes | Date |
| ------------- | ------------- | ------------- |
| 1.0 | First Version | May 2022 |

## 1.2. Overview

The use case of Crypto Currency Price Predictor users namely participant and admin which has been
determined in SRS document will be tested.

## 1.3. Scope

This document encapsulates the test plan of the use cases, test design specifications and the test
cases correspond to test plan.

## 1.4 Terminology
| Acronym | Definition |
| ------------- | ------------- |
| GUI | Graphical User Interface (GUI) |

# 2. Featues to Be Tested
This section lists and gives a brief description of all the major features to be tested. For each major feature there will be a Test Design Specification added at the end of this document.

## 2.1. Graphical User Interface (GUI)
In project, graphical user interface components are used. The GUI has three major parts.
Login/Register interfaces, crypto currencys’ values and movements and finally prediction display
interfaces.

# 3. Item Pass/Fail Criteria
## 3.1 Exit Criteria
* 100% of the test cases are executed
* 100% of the test cases passed
* All High and Medium Priority test cases passed

# 4. Test Design Specifications

## 4.1. Graphical User Interface (GUI)

### 4.1.1. Register Page
Register to the system by entering Username, Mail and password.

### 4.1.2. Login Page
Login to the system with Username or Email and password.
Do you have any account? redirect the user who is not a member of my site before to the regisater
page.

### 4.1.3. Forgot Password
A password with at least 8 characters, one uppercase, one lowercase, at least 1 symbol and number
is determined. There is a confirmation box for users who want to learn their daily rise or fall forecasts by e-mail.

### 4.1.4. Crypto Currency Graph
Find out the open close high low values by moving your mouse over the green or red candles.

### 4.1.5. Predicted Stability
Find the daily up/down predict values by hovering over the green/red arrow with your mouse.

### 4.1.6. Crypto Currency List
List of crypto currencies and their values. It is also button connect to Crypto Currency Graph as seen in 1.4.

### 4.1.7. Test Cases
List of all related test cases for given features are presented here.
| TC ID | Requirements | Priority |  Scenario Description |
| ------------- | ------------- | ------------- | ------------- |
| 3.1.1 |   | M | Select the “Sign In ” option. The button redirects the user to the “Login” page. |
| 3.1.2 |   | M | Select the “Log In ” option. The button redirects the user to the “Index” page. |
| 3.1.2 |   | M | Select the “Do you have any account?  ” option. The button redirects the user to the “Register” page. | 
| 3.1.3 |   | L | Select the “Forgot Password ” option to change password. |
| 3.1.3 |   | M | Select the “I want to receive notification mail. ” option to receive daily notification. |
| 3.1.4 |   | H | Find out the OHLC values by moving your mouse over the green and red candles. |
| 3.1.5 |   | H | Find the daily up/down values by hovering over the green/red arrow with your mouse. |
| 3.1.6 |   | M | List of crypto currencies and their values. It is also button connect to Crypto Currency Graph as seen in 1.4.|

## 4.2. Price Change Prediction Process

### 4.2.1. Performance Evaluation Accuracy Metric 
System tests the accuracy value for price change prediction accuracy with total number of two correct predictions (TP + TN) divided by the total number of a dataset (P + N).
### 4.2.2. Performance Evaluation Time Metric 
Model shall be trained everyday with updated windows at 3:00 AM Istanbul (GMT+03). Training shall be completed within 15 minutes.
### 4.2.3. Test Cases
List of all related test cases for given features are presented here.

| TC ID | Requirements | Priority |  Scenario Description |
| ------------- | ------------- | ------------- | ------------- |
| 4.2.1 |   | M | After the prediction process accuracy value is computed. |
| 4.2.2 |   | H | Prediction process runs at local host at exactly 3:00 AM Istanbul (GMT+03).  |
| 4.2.2 |   | L | Recorded prediction process runtime is recorded to be under 15 minutes.  |

# 5. Detailed Test Cases

| ID | 3.1.1|
| ------------- | ------------- |
| Purpose | Register into the system. |
| Requirements | - |
| Priority | M |
| Estimated Time Needed | 1 min |
| Dependency | A valid user account. |
| Setup | Register into system. |
| Procedure | Enter valid username, mail and password. |
| Clean Up | - |

| ID | 3.1.2|
| ------------- | ------------- |
| Purpose | Login into the system. |
| Requirements | - |
| Priority | M |
| Estimated Time Needed | 1 min |
| Dependency | User account should exist. |
| Setup | Sign into system. |
| Procedure | Enter valid and matched username, e-mail and password. |
| Clean Up | - |

| ID | 3.1.3 |
| ------------- | ------------- |
| Purpose | Reset password. |
| Requirements | - |
| Priority | L |
| Estimated Time Needed | 1 min |
| Dependency | E-mail or username entered by user should exist and valid. |
| Setup | Reset password. |
| Procedure | User will fill “e-mail or username” part and click reset password button. |
| Clean Up | - |

| ID | 3.1.4 |
| ------------- | ------------- |
| Purpose | Display crypto currencies’ OHCL values with candles. |
| Requirements | - |
| Priority | H |
| Estimated Time Needed | 1 min |
| Dependency | - |
| Setup | Display OHCL values. |
| Procedure | Application should have internet connection. |
| Clean Up | - |

| ID | 3.1.5 |
| ------------- | ------------- |
| Purpose | Display prediction arrows. |
| Requirements | - |
| Priority | H |
| Estimated Time Needed | 1 min |
| Dependency | Application should have internet connection. |
| Setup | Display predict result with green and red arrows. |
| Procedure | - |
| Clean Up | - |

| ID | 3.1.6 |
| ------------- | ------------- |
| Purpose | List of crypto currencies. |
| Requirements | - |
| Priority | M |
| Estimated Time Needed | 1 min |
| Dependency | Application should have internet connection. |
| Setup | Display crypto currencies’ values and dates. |
| Procedure | - |
| Clean Up | - |

| ID | Priority | Date Run | Result| Explanation|
| ------------- | ------------- |------------- | ------------- |
| 3.1.1 | M | 25.05.2022  | Pass | User registered in |
| 3.1.2 | M | 25.05.2022  | Pass | User logged in |
| 3.1.3 | L | 25.05.2022  | Pass | Password changed
| 3.1.4 | H | 25.05.2022  | Pass | OHLC Data Displayed |
| 3.1.5 | H | 25.05.2022  | Pass | Arrows Displayed |
| 3.1.6 | M | 25.05.2022  | Pass | Crypto Currencies Listed |
| 3.2.1 | M | 25.05.2022  | Pass | Accuracy Value Computed |
| 3.2.2 | H | 25.05.2022  | Pass | Automatic Model Training at 3:00 AM Istanbul (GMT+03) |
| 3.2.3 | L | 25.05.2022  | Pass | Prediction Process Under 15 mins. |

# 6. Summary of Test Result

| Priority | Numbers of TC’s | Executed| Passed |
| ------------- | ------------- |------------- | ------------- |
| H | 3 | 3 | 3 |
| M | 4 | 4 | 4 |
| L | 2 | 2 | 2 |
| Total| 9 | 9 | 9 |