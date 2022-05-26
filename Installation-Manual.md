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