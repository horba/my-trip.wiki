1. Make sure MSSQL database installed, runned and allows connections.
2. Open solution in Visual Studio.
3. Update file server\Entities\RepositoryContext.cs: replace string "Server=..." with your local sql server connection string.
4. Open Nuget Packages Console, choose "Entities" project and run command: Update-Database
![](https://i.imgur.com/gf2kAnS.png) 
5. Update file server\WebAPI\appsettings.Development.json: replase value of mssqlConnection param with your local sql server connection string.
6. Run WebAPI project using IIS or any other way
