Welcome to the Demo-master wiki!

This demo is tried to create with requirement of minimal configuration to explore Asp.Net Core with MVC. In this demo its tried to utilize the best features of ASP.NET Core available, with widely accepted other open source technologies that best best fits with ASP.NET Core.

Currently it has configured following technologies:
* ASP.NET Core 1.0
* Kestrel
* MVC
* Razor
* [Sass](https://leejames.wordpress.com/2016/05/09/working-with-sass-in-visual-studio-2015/)
* Bootstrap Sass

**Project Configuration explained:**
Minimal requirements to configure project with ASP.NET Core, it require a project to be created with
* Program.cs
* Startup.cs
* project.json

Where Program.cs is entry point that further create a host configured with Kestrel and Startup settings defined in Startup.cs having service configuration.  And project.json must have packages defined for .Net Core 1.0, ASP.NET core and Kestrel with framework netcoreapp and buildoption emitEntryPoint enabled are sufficient minimal settings to run a hello world web app running by default on port 5000.

Till now more technologies has been added.

Also, following more technologies are expected to be included in this project:
* Swashbuckle
* IoC container
* [Redis](http://redis.io/) | [StackExchange.Redis](https://github.com/StackExchange/StackExchange.Redis)
* [NLog](https://github.com/NLog/NLog.Extensions.Logging) and [Logs Settings](https://github.com/jivangoyal/Demo-master/wiki/Logging)
* [Nginx](http://rehansaeed.com/nginx-asp-net-core-depth)
* [Automapper](http://automapper.org/)
* [FluentValidation](https://github.com/JeremySkinner/FluentValidation)
* OAuth 2
* NUnit
* Moq
* Exceptions handling
* Webhooks
* [Docker](https://github.com/jivangoyal/Demo-master/wiki/Docker)
* Travis CI
* Appveyor
* Teamcity

**Brief Description:**
* [project.json file wiki](https://github.com/aspnet/Home/wiki/Project.json-file)
* [project.lock.json wiki](https://github.com/jivangoyal/Demo-master/wiki/project.lock.json)
* launchSettings.json
* appsettings.json : consisting of 2 sections i.e. (i) AppSettings (ii) Data 
e.g

		{
			"AppSettings": {
				"Title": "My ASP.NET Core Application"
			},		
			"Data": {
				"DefaultConnection": {
					"ConnectionString": "data source=.;
						initial catalog=Northwind;integrated security=true"
				}
			}
		}

Usage: Stored values can be read using ConfigurationBuilder and IConfiguration
* Startup.cs: 
  1. constructor: loads ConfigurationBuilder class and json settings read by class
  2. ConfigureServices: Adds plugs e.g. AddMvc, AddEntityFramework, AddSqlServer etc
  3. Configure: Add application configurations e.g. MVC routing 


Other useful references:
* [Various JSON files in ASP.NET 5](http://www.talkingdotnet.com/various-configuration-json-files-in-asp-net-5/): 
> 1. Global.json
> 2. appsetting.json
> 3. Project.json
> 4. launchsetting.json
> 5. bower.json
> 6. package.json
> 7. hosting.json