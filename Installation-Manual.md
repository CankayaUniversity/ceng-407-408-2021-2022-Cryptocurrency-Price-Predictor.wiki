Installation Manual
** For API and Server part:

***             -Install Visual Studio 2022 or higher version for maintain and update API application.
		-Install .NET6 Run Time
		-Hosting Bundle For .NET6
		-Install Windows Server 2012 or Kestrel(for Linux)
		-Internet Information Service IIS(for Windows)
		-Install MsSQL(optional)
	         Install these applications and tool to any computer which have internet connection.

** Preparation of Online API on IIS

***             -Open IIS, in Connections part which on left In IIS expand “Connections” and “Application 
                 Pools” and Create a new Application Pool.
		-Create Web Pages folder under the Connections tab.
		-Create a Web Page under Web Pages folder
		-Right click on web page you created before and click Explore
		-Paste documents you will take from API with using Visual Studio 2022 Publish option. We 
                 will explain that in after step.

** API Installation
		-You should open API project in Visual Studio 2022
		-open “appsettings.json”
		-Enter information like;
                -This code has a code-first data base, so you don’t need any data base in server computer.
		-After DB integration you should publish the API. Right click on solution which has a name 
                 the project in solution explorer.
		-Click the “Publish…” button and copy all things from the opened window. 
