## Requirements

- .NET Standard 2.0 or later (e.g. .Net Core 2.0 or .Net Framework 4.6.1)
- For web projects ASP.NET 2.1 is required
- SqlServer (Express) 2012 or later, or Azure SqlServer

## Main Nuget Packages

For a typical website you'll want to install the [Cofoundry.Admin](https://www.nuget.org/packages/Cofoundry.Web.Admin) Nuget package which will install all of the main packages. Here's a summary of what each package contains.

#### Cofoundry.Core

- Contains all the core framework interfaces and default implementations
- Not usually directly installed unless you're creating a plugin

#### Cofoundry.Domain

- Contains the data and domain models and logic.
- Contains the database installation scripts
- Dependent on Cofoundry.Core
- Not usually installed directly unless you're creating a plugin or non-web project

#### Cofoundry.Web

- Contains website specific functionality, the routes for CMS content and various other helpers and website specific framework hooks
- Dependent on Cofoundry.Domain
- Only installed directly if you don't need the admin panel in your site.

#### Cofoundry.Admin

- Contains the admin panel
- Dependent on Cofoundry.Web
- This is the package you install to get the full Cofoundry web and content editing stack.

## Creating a new Cofoundry Web Application

#### Creating the site

This is just an example of how you'd typically create a new site, but you can quite easily add Cofoundry to an existing site. Cofoundry database objects are namespaced under their own schema so there shouldn't be any issue with installing to an existing database.

1. Open Visual Studio 2017 and create a new *ASP.NET Core Web Application* project using ASP.Net Core 2.0.

2. Choose the *Empty* project template.

3. Create an empty database in SQL Server.

4. Install the [Cofoundry.Web.Admin](https://www.nuget.org/packages/Cofoundry.Web.Admin/) Nuget package

#### Configuring the site

The Nuget installation is intended to be unobtrusive to avoid causing conflicts with your existing configuration and settings, however, there are a few manual changes you'll need to make to your application to get up and running. 

1. Open your *appsettings.json* and add a connection string named 'Cofoundry' that points to the database you just created

```js
{
  "Cofoundry": {

    "Database": {
      "ConnectionString": "Server=.\\sqlexpress;Database=MyCofoundrySite;Integrated Security=True;MultipleActiveResultSets=True"
    }

  }
}
```

2. Amend your Startup.cs file to bootstrap Cofoundry:

Note that exception handling and static file handling is initialized by Cofoundry so we can remove these parts from the startup file.

```csharp
using Microsoft.AspNetCore.Builder;
using Microsoft.AspNetCore.Hosting;
using Microsoft.Extensions.DependencyInjection;
using Microsoft.Extensions.Configuration;
using Cofoundry.Web;

namespace MySite 
{
    public class Startup
    {
        public IConfiguration Configuration { get; }

        public Startup(IConfiguration configuration)
        {
            Configuration = configuration;
        }

        public void ConfigureServices(IServiceCollection services)
        {
            services.Configure<CookiePolicyOptions>(options =>
            {
                // This lambda determines whether user consent for non-essential cookies is needed for a given request.
                options.CheckConsentNeeded = context => true;
                options.MinimumSameSitePolicy = SameSiteMode.None;
            });
            
            // Register Cofoundry with the DI container. Must be run after AddMvc
            services
                .AddMvc()
                .AddCofoundry(Configuration);
        }

        public void Configure(IApplicationBuilder app, IHostingEnvironment env)
        {
            if (!env.IsDevelopment())
            {
                app.UseHsts();
            }

            app.UseHttpsRedirection();
            
            // Register Cofoundry into the pipeline. As part of this process it also initializes 
            // the MVC middleware and runs additional startup tasks.
            app.UseCofoundry();
        }
    } 
}
```

3. Ensure your Cofoundry project is compatible with view pre-compilation by setting `MvcRazorExcludeViewFilesFromPublish` and `MvcRazorExcludeRefAssembliesFromPublish` to false in your .csproj project file (see [deployment documentation](deployment-&-publishing) for reasons why):

```xml
<Project Sdk="Microsoft.NET.Sdk.Web">

  <PropertyGroup>
    <TargetFramework>netcoreapp2.1</TargetFramework>
    <MvcRazorExcludeViewFilesFromPublish>false</MvcRazorExcludeViewFilesFromPublish>
    <MvcRazorExcludeRefAssembliesFromPublish>false</MvcRazorExcludeRefAssembliesFromPublish>
  </PropertyGroup>
  
  <!-- other nodes removed for clarity -->
  
</Project>
```

4. Start the application and you will be greeted with the setup screen, use this to register an administrator account.
 
Congratulations, you've installed Cofoundry! For more information on the startup process see [Website Startup](Website-Startup).

As a next step, you might want to start by creating some [pages](https://github.com/cofoundry-cms/cofoundry/wiki/Pages) or defining some [custom entities](https://github.com/cofoundry-cms/cofoundry/wiki/Custom-Entities).

## Additional plugins

Note that some features of Cofoundry require additional plugins to be installed in order to use them, this includes [Images](https://github.com/cofoundry-cms/cofoundry/wiki/Images), [Background Tasks](https://github.com/cofoundry-cms/cofoundry/wiki/Images) and [Mail](https://github.com/cofoundry-cms/cofoundry/wiki/Mail). 

Check the documentation on each of these areas for more information.