# Installation Manual
## For API and Server part:
1. Install Visual Studio 2022 or higher version for maintain and update API application.
2. Install .NET6 Run Time
3. Hosting Bundle For .NET6
4. Install Windows Server 2012 or Kestrel(for Linux)
5. Internet Information Service IIS(for Windows)
6. Install MsSQL(optional)

## Preparation of Online API on IIS
1. Open IIS, in Connections part which on left In IIS expand “Connections” and “Application Pools” and Create a new Application Pool.
2. Create Web Pages folder under the Connections tab.
3. Create a Web Page under Web Pages folder
4. Right click on web page you created before and click Explore
5. Paste documents you will take from API with using Visual Studio 2022 Publish option. We will explain that in after step.

## API Installation:
1. You should open API project in Visual Studio 2022
2. open “appsettings.json”
3. Enter information like;
![API_appsettings](https://user-images.githubusercontent.com/47689522/170584910-08a02abf-757e-4ffc-abc7-aab644de78d7.png)
4. This code has a code-first data base, so you don’t need any data base in server computer.
5. After DB integration you should publish the API. Right click on solution which has a name the project in solution explorer.
6. Click the “Publish…” button and copy all things from the opened window. 

## ML Model Installation:
* Download Python 3.10 https://www.python.org/downloads/
* Download pip for Windows

* Open Command Prompt:
** curl https://bootstrap.pypa.io/get-pip.py -o get-pip.py
python get-pip.py

* To run PIP from any location, you need to add it to Windows environment variables to avoid getting the "not on PATH" error. To do so, follow the steps outlined below:
1. Open the System and Security window by searching for it in the Control Plane.
2. Navigate to System settings.

![ml_pic1](https://user-images.githubusercontent.com/47689522/170585535-fa5ccbd3-1260-4483-8faa-9b2eed3bf4f2.png)

3. Then, select Advanced system settings.

![ml_pic2](https://user-images.githubusercontent.com/47689522/170585620-03b4c2f8-133b-4493-aa37-e2f28e73b807.png)

4. Open the Environment Variables and double-click on the Path variable in the System Variables.

![ml_pic3](https://user-images.githubusercontent.com/47689522/170585663-522924c6-c44e-4958-aca5-0e4ad2833002.png)

5. Next, select New and add the directory where you installed PIP.
6. Click OK to save the changes.

### Install Libraries
* pip install numpy
* pip install matplotlib
* pip install seaborn
* pip install pandas
* pip install scikit-learn
* pip install yfinance

To download Ta-lib library for indicators:
1. Go to the following page: https://www.lfd.uci.edu/~gohlke/pythonlibs/#ta-lib
• Choose your version of python: cp35 means Python 3.5 (64 bit for example) (In our case TA_Lib 0.4.24 cp310 cp310 win_amd64.whl)
2. Download the package and unzip in ...\Python\Python35\Scripts
3. Go on cmd and in the same directory (...\Python\Python35\Scripts) execute the following command:
** pip install TA_Lib-0.4.17-cp35-cp35m-win_amd64.whl

### Run The Script
* Save the script under the same directory you install the libraries (for ex C:\User\uname)
* Open command prompt and enter:
* python run.py 