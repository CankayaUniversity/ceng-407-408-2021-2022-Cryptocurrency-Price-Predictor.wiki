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
* “Main Page” interface consisting of price prediction data display for Guest and Registered Users to see.
* “Login Page” interface consisting of username and password fields which Registered Users use to access their personalized profiles. 
* “Register Page” interface consisting of email address, username, and password fields which allow Guest users to become Registered Users.
* “Change Password Page” interface consisting of verification code and new password fields which allow Registered Users to change their existing password.
* “Coin Summary Page” interface consisting of visualization tools to display personalized time versus predicted price graph of selected cryptocurrencies for only Registered Users to see.
* “Coin Discussion Page” interface consisting of create threads and view threads sections which allow only Registered Users to share their comments and insights about a specific cryptocurrency.
* “Profile Page” interface consisting of name, email and collections sections for only Registered Users to see.
## Screen Definitions
### Main Page
The Cryptocurrency Price Predictor System logo "CryptoCast" is displayed at the top of the page. Guest and Registered users see this page first. There are three box designs which contain Current Value, Predicted Value and Combined Current/Predicted Value Graph for three of the most popular cryptocoins such as Bitcoin, Etherium and XRP. Each value display and graph show dates which are clickable buttons that can be set to hours, days and weeks if desired. Lastly, there is a "≡" button which the users can click to be redirected to Login, Register, Coin Summary, and Profile pages. 

### Login Page
![Figure 5.1 Login Page](https://github.com/turkanispak/CENG407_CryptoCast_Images/blob/main/Login%20Page.png)
The Cryptocurrency Price Predictor System logo "CryptoCast" is displayed at the top of the page. Registered users can log in to Cryptocurrency Price Predictor System using a username and password. There are two text input areas for username and password and a button to log in. There are also two other buttons which the Registered user can click to be directed to Password Reset page if they forgot their password and Guest user can click to be directed to Register Page if they want to create an account. Lastly, there is a "<" button which the users can click to be directed to the Main page. 

### Password Reset Page
![Figure 5.1 Login Page](https://github.com/turkanispak/CENG407_CryptoCast_Images/blob/main/Password%20Reset%20Page.png)
The Cryptocurrency Price Predictor System logo "CryptoCast" is displayed at the top of the page. Password Reset page is designed for Registered users who do not have access to their Profile page. There is one text input area for username or email and a button to submit input which sends a password reset link to registered email. There is also one other button which the Guest user can click to be directed to Register Page if they want to create an account. Lastly, there is a "<" button which the users can click to be directed to the Main page. 

### Change Password Page
![Figure 5.1 Login Page](https://github.com/turkanispak/CENG407_CryptoCast_Images/blob/main/Change%20Password%20Page.png)
The Cryptocurrency Price Predictor System logo "CryptoCast" is displayed at the top of the page. Change Password Reset page is designed for Registered users who have access to their Profile Page. There are four text input areas for email or username, current password and two new password areas which are used for verification purposes. There is button to submit password change and a "<" button which the users can click to be directed to the Main page. 


### Register Page
![Figure 5.1 Login Page](https://github.com/turkanispak/CENG407_CryptoCast_Images/blob/main/Register%20Page.png)
The Cryptocurrency Price Predictor System logo "CryptoCast" is displayed at the top of the page. Guest users can create a new account to log in to Cryptocurrency Price Predictor System using an email address, username and password. There are four text input areas for email, username, and two password areas which are used for verification purposes. There is a button to create account and a "<" button which the users can click to be directed to the Main page. 

### Profile Page
The Cryptocurrency Price Predictor System logo "CryptoCast" is displayed at the top of the page. Registered users can see their account details such as username and email information. There is a button to change password which the users can click to be directed to the Change Password page, a collections button which the users can click to be directed to the Collections page and a Prefferred Currency dropdown menu which the users can click to select desired currency type displayed in the application. Lastly there is a "<" button which the users can click to be directed to the Main page.

### Coin Summary Page
The Cryptocurrency Price Predictor System logo "CryptoCast" is displayed at the top of the page. Coin Summary Page is only accessible to Registered users and it is very similar to Main page design in the sense that there can be a number of box designs which contain Current Value, Predicted Value and Combined Current/Predicted Value Graph for any selected cryptocurrency. Each value display and graph show dates which are clickable buttons that can be set to hours, days and weeks if desired. These box designs are also expandable, by clicking “+Add Widget” button, the user can choose to personalize their selected cryptocurrency box by adding features such as prediction accuracy or Actual vs. Predicted Price Overlay Graph. Lastly there is a "<" button which the users can click to be directed to the Main page.

### Coin Discussion Page
The Cryptocurrency Price Predictor System logo "CryptoCast" is displayed at the top of the page. Total number of members and online members are displayed under Coin Discussion Page header. Username and Post title is shown below Posts header for each post in a preview form. Each preview has a upvote and downvote counter which other users can vote on and a tag that categorizes each post such as “News” or “Discussion”.  Lastly there is a "<" button which the users can click to be directed to the Main page.

# Process Design
## Use Cases
### Administrator Use Cases:
| Use Case Name: | Manage Users  |
| ------------- | ------------- |
| Use Case Number: | 1 | 
| Actors: | Administrator | 
| Overview: | This use case captures the process of creating, deleting, and managing users within the system. | 
| Typical Flow Description:  | |
| Precondition: | |
|1. The User must not use an existing account email. | 
| Postcondition: | |
|1. A confirmation e-mail is sent to user by the system.  | 
 
| Alternative Flow Description: | |
| 1. The user can not register the system. |
| 2. The administrator can create user. | 


Typical Flow Description: 
1. After the registration is completed, the Administrator approves the registrations through the system. 
2. The Administrator can give users specific permissions and prohibitions.
3. The Administrator can delete user.
4. A confirmation e-mail is sent to user by the system. 






