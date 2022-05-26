# 1. Introduction
## Purpose
The purpose of this document is to describe the Cryptocurrency Price Change Predictor System application which is named “CryptoCast”. Main purpose of this application is to provide classification or regression for a selected cryptocurrency. Therefore, “CryptoCast” application is developed for users who want to get predicted price change information about of cryptocoins. The user will also be able to register and build profile in which they can track multiple types of cryptocoins and discuss topics based on the current cryptocoin market.

## Scope
The scope of this document is to provide in-depth details about the essential components of the Cryptocurrency Price Change Predictor System. This documents consists of Cryptocurrency Price Change Predictor System design principles and its specifications, application functionalities and meanings. This document will adhere to definitions declared in SRS document.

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
* “Design Considerations” subsection covers the tools used for this project and explains the motive behind their selection.
* “Architecture” subsection presents software and hardware architecture diagrams which describes the project.
* “System Interfaces” subsection gives information about the database and application framework. 
* “User Interface Design” sybsection presents figures and comments about GUI design used in the project.
* “Process Design” subsection explains use cases and sequence diagrams for each type of user.
* “Database Design” subsection presents an ER diagram of the database and table of field explanations which gives a more detailed information about the database relations used in this project. 

# 2. Design Considerations
## Approach
• The data is separated into time intervals ranging from one hour to one month.

• Each sample of data will be saved in the database.

• The data is available in.csv format.

• Using libraries such as Scikit-learn, Pandas, and Seaborn, machine learning methods will be evaluated and compared using Coinmarketcap and Kaggle Cryptocurrency datasets and market data will be downloaded from YahooFinance daily.

• Ensemble techniques will be investigated, which is a machine learning methodology that seeks to use many base models to build an ideal prediction model.

• If there is an issue, administrators can halt any cryptocurrency projections.

• After studying comparable projects and research publications, the precise ML method to be utilized will be determined.

• For estimate, the ML with the best training and accuracy will be utilized.

• An anticipated price chart of the selected currency vs time is generated using visualization tools. The user may see the actual price and the previously anticipated price as an overlay graph to see how accurate the forecast was.

• For the created application, evaluation methods such as accuracy parameter, confusion matrix, autocorrelation function, enhanced Dickey-Fuller test for machine learning algorithms, and usability testing methods will be used to test the proposed methods and systems.
## Tools Used
•	The system will use classifications methods such as AdaBoost, XGBoost, and Support Vector Machine(SVM) to anticipate utilizing a web application and a native Android application .

•	A CUDA competent GPU is required for the server and application to produce predictions as rapidly as feasible.

•	Any browser that supports HTML 5 and is Java-enabled will be able to use the program.

•	TCP/IP stands for Transmission Control Protocol/Internet Protocol. HyperText Transfer Protocol (HTTP, default port=80) will be used for communication between the web server and the client at the highest level.

•	We'll use the Recat.js library for data visualization.
## Constraints
There is no constriction.
## Assumptions and Dependencies
There is no system for CryptoCast design.
# 3. Architecture
## Hardware Architecture
![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Cryptocurrency-Price-Predictor/blob/main/wiki-images/HardwareArchitecture.PNG)
## Software Architecture
![](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Cryptocurrency-Price-Predictor/blob/main/wiki-images/SoftwareArchitecture.PNG)

# 4. System Interfaces
To store and retrieve data from a Microsoft SQL database, the system will connect to a REST API created with.NET Core. Transmission Control Protocol/Internet Protocol (TCP/IP) is the default communication protocol for data transmission between the server and the client. HyperText Transfer Protocol (HTTP, default port=80) will be used for communication between the web server and the client at the highest level. At least HTML version 5 is required, as well as Java.
## External System Interfaces
There are no external system interfaces needed.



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
![Figure 5.1 Main Page](https://github.com/turkanispak/CENG407_CryptoCast_Images/blob/main/Main%20Page.png)
* Figure 5.1 Main Page

The Cryptocurrency Price Predictor System logo "CryptoCast" is displayed at the top of the page. Guest and Registered users see this page first. There are three box designs which contain Current Value, Predicted Value and Combined Current/Predicted Value Graph for three of the most popular cryptocoins such as Bitcoin, Etherium and XRP. Each value display and graph show dates which are clickable buttons that can be set to hours, days and weeks if desired. Lastly, there is a "≡" button which the users can click to be redirected to Login, Register, Coin Summary, and Profile pages. 

### Login Page
![Figure 5.2 Login Page](https://github.com/turkanispak/CENG407_CryptoCast_Images/blob/main/Login%20Page.png)
* Figure 5.2 LoginPage

The Cryptocurrency Price Predictor System logo "CryptoCast" is displayed at the top of the page. Registered users can log in to Cryptocurrency Price Predictor System using a username and password. There are two text input areas for username and password and a button to log in. There are also two other buttons which the Registered user can click to be directed to Password Reset page if they forgot their password and Guest user can click to be directed to Register Page if they want to create an account. Lastly, there is a "<" button which the users can click to be directed to the Main page. 

### Password Reset Page
![Figure 5.3 Password Reset Page](https://github.com/turkanispak/CENG407_CryptoCast_Images/blob/main/Password%20Reset%20Page.png)
* Figure 5.3 Password Reset Page

The Cryptocurrency Price Predictor System logo "CryptoCast" is displayed at the top of the page. Password Reset page is designed for Registered users who do not have access to their Profile page. There is one text input area for username or email and a button to submit input which sends a password reset link to registered email. There is also one other button which the Guest user can click to be directed to Register Page if they want to create an account. Lastly, there is a "<" button which the users can click to be directed to the Main page. 

### Change Password Page
![Figure 5.4 Change Password Page](https://github.com/turkanispak/CENG407_CryptoCast_Images/blob/main/Change%20Password%20Page.png)
* Figure 5.4 Change Password Page

The Cryptocurrency Price Predictor System logo "CryptoCast" is displayed at the top of the page. Change Password Reset page is designed for Registered users who have access to their Profile Page. There are four text input areas for email or username, current password and two new password areas which are used for verification purposes. There is button to submit password change and a "<" button which the users can click to be directed to the Main page. 


### Register Page
![Figure 5.5 Register Page](https://github.com/turkanispak/CENG407_CryptoCast_Images/blob/main/Register%20Page.png)
* Figure 5.5 Register Page

The Cryptocurrency Price Predictor System logo "CryptoCast" is displayed at the top of the page. Guest users can create a new account to log in to Cryptocurrency Price Predictor System using an email address, username and password. There are four text input areas for email, username, and two password areas which are used for verification purposes. There is a button to create account and a "<" button which the users can click to be directed to the Main page. 

### Profile Page
![Figure 5.6 Profile Page](https://github.com/turkanispak/CENG407_CryptoCast_Images/blob/main/Profile%20Page.png)
* Figure 5.6 Profile Page

The Cryptocurrency Price Predictor System logo "CryptoCast" is displayed at the top of the page. Registered users can see their account details such as username and email information. There is a button to change password which the users can click to be directed to the Change Password page, a collections button which the users can click to be directed to the Collections page and a Prefferred Currency dropdown menu which the users can click to select desired currency type displayed in the application. Lastly there is a "<" button which the users can click to be directed to the Main page.

### Coin Summary Page
![Figure 5.7 Coin Summary Page](https://github.com/turkanispak/CENG407_CryptoCast_Images/blob/main/Coin%20Summary%20Page.png)
* Figure 5.7 Coin Summary Page

The Cryptocurrency Price Predictor System logo "CryptoCast" is displayed at the top of the page. Coin Summary Page is only accessible to Registered users and it is very similar to Main page design in the sense that there can be a number of box designs which contain Current Value, Predicted Value and Combined Current/Predicted Value Graph for any selected cryptocurrency. Each value display and graph show dates which are clickable buttons that can be set to hours, days and weeks if desired. These box designs are also expandable, by clicking “+Add Widget” button, the user can choose to personalize their selected cryptocurrency box by adding features such as prediction accuracy or Actual vs. Predicted Price Overlay Graph. Lastly there is a "<" button which the users can click to be directed to the Main page.

### Coin Discussion Page
![Figure 5.8 Coin Discussion Page](https://github.com/turkanispak/CENG407_CryptoCast_Images/blob/main/Coin%20Discussion%20Page.png)
* Figure 5.8 Coin Discussion Page

The Cryptocurrency Price Predictor System logo "CryptoCast" is displayed at the top of the page. Total number of members and online members are displayed under Coin Discussion Page header. Username and Post title is shown below Posts header for each post in a preview form. Each preview has a upvote and downvote counter which other users can vote on and a tag that categorizes each post such as “News” or “Discussion”.  Lastly there is a "<" button which the users can click to be directed to the Main page.

# 6. Process Design
## 6.1 Use Cases
### 6.1.1 Administrator Use Cases:
![Administrator Use Case Diagram](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Cryptocurrency-Price-Predictor/blob/main/wiki-images/AdminUseCaseDiagram.PNG)
* Use Case Diagram 1

### 6.1.1.1.
| Use Case Name: | Manage Users  |
| ------------- | ------------- |
| Use Case Number: | 1 | 
| Actors: | Administrator | 
| Overview: | This use case captures the process of creating, deleting, and managing users within the system. | 
| Precondition: | The User must not use an existing account email. |
| Postcondition: | A confirmation e-mail is sent to user by the system. |

| Typical Flow Description:  |
| ------------- |
| 1. The Administrator can give users specific permissions and prohibitions. |
| 2. The Administrator can delete user. |
| 3. A confirmation e-mail is sent to user by the system. |

| Alternative Flow Description: | 
| ------------- |
| 1. The user can not register the system. |
| 2. The administrator can create user. |

### 6.1.1.2.
| Use Case Name: | Manage Data |
| ------------- | ------------- |
| Use Case Number: | 2 | 
| Actors: | Administrator | 
| Overview: | This use case captures the process of creating, updating and deleting data within the system in order to make predictions. | 
| Precondition: | The data must not duplicate |
| Postcondition: | The result of the data entry must affect the system behavior positively. |

| Typical Flow Description:  |
| ------------- |
| 1. The Administrator can upload new coin data to system.  |
| 2. The Administrator can change the existing coin data. |
| 3. The Administrator can delete coin data. |
| 4. The Administrator saves the changes in database. |

| Alternative Flow Description: | 
| ------------- |
| 1. The data is duplicated. |
| 2. The Administrator finds and deletes the duplicate data. |
| 3. The Administrator saves the changes in database. |

### 6.1.2. User Use Cases:
![User Use Case Diagram](https://github.com/CankayaUniversity/ceng-407-408-2021-2022-Cryptocurrency-Price-Predictor/blob/main/wiki-images/UserUseCaseDiagram.PNG)
* Use Case Diagram 2

### 6.1.2.1
| Use Case Name: | Access System |
| ------------- | ------------- |
| Use Case Number: | 3 | 
| Actors: | User | 
| Overview: | This use case captures the process of registering, logging in, changing password and other base actions the User can take within the system. | 
| Precondition: | The User must not use an existing account email. |
| Postcondition: | The User should access all pages within his/her permissions and navigate in system without any problem. |

| Typical Flow Description:  |
| ------------- |
| 1. The User registers to system.|
| 2. A confirmation email is sent to User. |
| 3. The User can log in the system after confirming the email. |
| 4. The User can change password. |

| Alternative Flow Description: | 
| ------------- |
| 1. The User has already had an account. |
| 2. The User can directly log in to system. |

### 6.1.2.2
| Use Case Name: | Search Coin |
| ------------- | ------------- |
| Use Case Number: | 4 | 
| Actors: | User | 
| Overview: | This use case captures the process of searching and navigating through coin information within the system. | 
| Precondition: | The User must be registered. |
| Postcondition: | The User can display the information. |

| Typical Flow Description:  |
| ------------- |
| 1. The User is in Coin Summary Page.|
| 2. The User can see the details about the searched coin.|
| 3. The User can view predicted price graphs about the searched coin.   |
| 4. The User can jump to Coin Discussion page. |
| 5. The User can create thread about the coin.  |
| 6. The user can comment on an existing thread.  |

| Alternative Flow Description: | 
| ------------- |
| 1. The User searches a coin. |
| 2. The coin information does not exist within the system.|
| 3. The User can make a request about a new coin.|

### 6.1.2.3
| Use Case Name: | Manage Favorites |
| ------------- | ------------- |
| Use Case Number: | 5 | 
| Actors: | User | 
| Overview: | This use case captures the process of managing the system profile according to preferences. | 
| Precondition: | The User must be registered. |
| Postcondition: | The User should be notified about the coins in the collection. |

| Typical Flow Description:  |
| ------------- |
| 1. The User is in Profile page.|
| 2. The User can create a collection.|
| 3. The User can add coins to the created collection.  |
| 4. The System considers the coins within the collection as favorized. |
| 5. The System makes suggestions according to coins in the collection.  |

# Database Design
There are 3 tables in the planned database of the system. The tables are User, Reading, Location and Reading Type. Their content is explained in their respective table definition sections.

## Table Definitions

### User
| Field | Type | Decription |
| ------------- | ------------- | ------------- |
| ID | Integer | Auto generated positive integer id for table entry |
| UserName | CharField | Username of the user |
| Password | CharField | Password of the user |
| Email | EmailField | Email of the user |
| Name | CharField | First name of the user |
| Surname | CharField | Last name of the user |
| AuthorityLevel | Integer | Level of moderation authortiy of user (0 for regular user) |

### Message
| Field | Type | Decription |
| ------------- | ------------- | ------------- |
| ID | Integer | Auto generated positive integer id for messages |
| SenderId | Integer | Message's sender id number |
| Date | DateTimeField | Messages's send date |
| Topic | CharField | Message's topic |
| Body | CharField | Body of message |

### Coin
| Field | Type | Decription |
| ------------- | ------------- | ------------- |
| ID | Integer | Auto generated positive integer id for coins |
| Name | CharField | Coin name |
| Price | Float | Price of the coin on the specified date |
| Volume | Float | Volume of the coin on the specified date |
| Change | Float | Change of the coin on the last 24 hours (with %) |
| Date | DateTimeField | Messages's send date |