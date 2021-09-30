As a quick rundown of the four layers per module:
- .Api: Just the ASP.NET Core stuff - controllers calling the Application layer through MediatR
- .Application: MediatR commands/queries - logic goes here, DTO models go here - automap from domain models to DTOs in the MediatR request handlers
- .Core The domain models, core services - things that only use models without external concrete dependencies, repository interfaces (provide the methods, but no implementation)
- .Infrastructure The implementation of the repository interfaces - this is where you worry about your data access layer - simply use marten, you can essentially copy paste my code, but change the models
In terms of authentication/authorization, use the .AddMomentumAuthentication/Authorization extension methods found in Momentum.Framework.Core
To your ASP.NET Core services
Then just add normal .UseAuthentication/.UseAuthorization to your pipeline
Ok I don't have an example in that code yet, but to check user roles (momentum domain roles), add services.AddSingleton<ICurrentUserService, CurrentUserService>(); to your services
Then inject ICurrentUserService as normal
And use the _currentUserService.HasRole(role); method to check for domain roles
Domain roles are here: https://github.com/momentum-mod/website/blob/rewrite/api/src/Modules/Users/Momentum.Users.Core/Models/Roles.cs