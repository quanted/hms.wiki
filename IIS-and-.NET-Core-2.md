# IIS Update for .NET Core 2

[Microsoft documentation](https://docs.microsoft.com/en-us/aspnet/core/publishing/iis?tabs=aspnetcore2x)   
Assuming server has an existing IIS installed and running.   

### Setup Procedure:   
  - Download and install the .NET Core windows server hosting bundle     
  - Restart the system to get the changes to the system PATH   
  - Copy the application’s directory, publish the solution as FolderProfile, to your desired location.   
  - Create the web app in IIS, in the Application Pools create a new profile and set the ‘.NET CLR version’ to ‘No Managed Code’.   
  - Confirm proper permissions are set for the process model and the directory of your app files.   
  - Restart IIS applications.   

### Troubleshooting:   
  - In the app directory, edit web.config and turn stdoutLogEnabled="false" to stdoutLogEnabled="true" and that at the root directory of the application there is a log directory.  
  - Verify that Startup.cs is correctly set up in ConfigureServices and Configure.   
  - Check static file paths.   
