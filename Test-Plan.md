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

# 3. Test Design Specifications

## 3.1. Graphical User Interface (GUI)

### 3.1.1. Register Page
Register to the system by entering Username, Mail and password.

### 3.1.2. Login Page
Login to the system with Username or Email and password.
Do you have any account? redirect the user who is not a member of my site before to the regisater
page.

### 3.1.3. Forgot Password
A password with at least 8 characters, one uppercase, one lowercase, at least 1 symbol and number
is determined. There is a confirmation box for users who want to learn their daily rise or fall forecasts by e-mail.

### 3.1.4. Crypto Currency Graph
Find out the open close high low values by moving your mouse over the green or red candles.

### 3.1.5. Predicted Stability
Find the daily up/down predict values by hovering over the green/red arrow with your mouse.

### 3.1.6. Crypto Currency List
List of crypto currencies and their values. It is also button connect to Crypto Currency Graph as seen in 1.4.

### 3.1.7. Test Cases
List of all related test cases for given features are presented here.
| TC ID | Requirements | Priority |  Scenario Description |
| ------------- | ------------- | ------------- | ------------- |
| 1.1 |   | M | Select the “Sign In ” option. The button redirects the user to the “Login” page. |
| 1.2 |   | M | Select the “Log In ” option. The button redirects the user to the “Index” page. |
| 1.2 |   | M | Select the “Do you have any account?  ” option. The button redirects the user to the “Register” page. | 
| 1.3 |   | L | Select the “Forgot Password ” option to change password. |
| 1.3 |   | M | Select the “I want to receive notification mail. ” option to receive daily notification. |
| 1.4 |   | H | Find out the OHLC values by moving your mouse over the green and red candles. |
| 1.5 |   | H | Find the daily up/down values by hovering over the green/red arrow with your mouse. |
| 1.6 |   | M | List of crypto currencies and their values. It is also button connect to Crypto Currency Graph as seen in 1.4.|



