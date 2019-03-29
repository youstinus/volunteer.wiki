# .NET Core RESTful Web API services  
## Entity Framework with migrations from models  

## Prepare MSSQL server database  
Download and install MSSQL Express database (remember connections at the end of installation)  
Download SSMS (Microsoft SQL Server Management Studio)  
Connect to database using SSMS by providing server name  

## Prepare back-end service  
Open appsettings.json and edit connection string to match your current database   
Restore NuGet packages (right click on solution)   
Build solution   
Open NuGet package manager console (Tools -> NuGet package manager -> package manager console)   
Type commands:   
`add-migration`   
Enter name, example: (Name: Initial)   
`update-database`   
If there were no errors, check SSMS if new database was created.   
Run WebAPI projects with IIS Express   
Browser should open with swagger on url:   
`https://localhost:44300/swagger`   
   