# **Getting these settings from ASP.NET Core**

The way to get these settings from our ASP.NET Core is accessing to the injected environment variables. Hence we have to load these environment variables into our Configuration in the Startup.cs file:


        `public Startup(IHostingEnvironment env)`
        `{`

            `var builder = new ConfigurationBuilder()`

                `.SetBasePath(env.ContentRootPath)`

                `.AddJsonFile("appsettings.json", optional: false, reloadOnChange: true)`

                `.AddJsonFile($"appsettings.{env.EnvironmentName}.json", optional: true)`

                `.AddEnvironmentVariables();`

            `Configuration = builder.Build();`

        `}`

## **Grouped in sections**
In ASP.NET Core we can group our related settings in sections, one group for the connection string, another one for Application Insights configuration, another for  AzureAD...

An example of appsettings.json file would be:

![appsetting.json](https://i.stack.imgur.com/gIAs5.png)

If we want, for example, to retrieve the AzureAD's ClientId we could get it through our Configuration: `Configuration["Authentication:AzureAd:ClientId"]` or the Application Insights' InstrumentationKey: `Configuration["ApplicationInsights:InstrumentationKey"]`

## **Overriding nested keys in Azure App Services (through environment variables)**
To override nested keys in the App Settings section we can define a variable using the full path `Authentication:AzureAd:ClientId `as name or using double underscore` Authentication__AzureAd__ClientId`

## **Connection Strings**

To get the connection string named "Redis" defined in the appsettings.json file we could just use the same approach that we used earlier: `Configuration["ConnectionStrings:Redis"]`.

However there's a better way to access to the connection strings, an extension method `Configuration.GetConnectionString("Redis")` which when is loading the keys from the `appsettings.json` file is just acting as a Shorthand for the` ConnectionStrings` section but when is working with the environment variables that Azure App Services defines for the connection strings is able to locate the "Redis" connection string regardless of the type the connection string has in the portal: SQL Server, MySQL, SQL Database or Custom.

So we can use` Configuration.GetConnectionString("Redis")` to get a development connection string from our `appsettings.json` file and override it setting a different one in the Connection String panel of our Web App when the application is deployed and running in Azure.
