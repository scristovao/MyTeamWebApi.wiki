MyTeamWebApi is a sample solution produced with .Net Core v.2.1. following MVC WebApi architecture.

Prerequisites for rebuild and debugging: .NET Core 2.1 SDK (https://microsoft.com/net/core).

Instructions:
* Start the API: <project folder>\dotnet run;
* API enpoint: https://localhost:5001/api/teams
* Run tests: <test project folder>\dotnet test;

Additional Notes: 
* Logging is performed against the file system and uses the Serilog nuget package.
* Test project was built using XUnit and Moq libraries.
* Both API and Test projects were created using VS Code and it's settings were uploaded.