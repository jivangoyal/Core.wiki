In Startup.cs -> Configure -> `loggerFactory.AddConsole();`

This cause console will show you what’s going on “under the hood”.


**Microsoft.Extensions.Logging** : a new common logging subsystem that makes it possible to use the same logging code but target different log providers.

**Third party loggers**
**NLOG**
in project.json, `"NLog.Extensions.Logging": "1.0.0-*"`
in Startup.cs -> Configur -> `loggerFactory.AddNLog();`

**LOG4NET**
in project.json, `"dotnetliberty.AspNet.log4net": "1.0.0-beta8"`
in Startup.cs -> Configur -> `loggerFactory.AddLog4Net();`

**SERILOG**
in project.json, `"Serilog.Extensions.Logging": "1.0.0"`
in Startup.cs -> Configur -> `loggerFactory.AddSerilog();`
