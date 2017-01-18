## Requirements

- .Net 4.6.1 or later
- SqlServer (Express) 2012 or later, or Azure SqlServer
- SqlServer 2008 R2 should work but is untested

*Note: We intend to migrate to Asp.Net Core soon, see [Status and Roadmap](Status-and-Roadmap)*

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

### DI Integration Nuget Packages

Cofoundry relies heavily on dependency injection, but does not depend on any specific DI framework. Instead you can integrate your favourite DI framework by installing one of the [Cofoundry Dependency Injection packages](https://www.nuget.org/packages?q=Cofoundry+DependencyInjection)

For more on how DI works in Cofoundry, see [Dependency Injection](Dependency+Injection)

## Creating a new Cofoundry Web Application

#### Creating the site

This is just an example of how you'd typically create a new site, but you can quite easily add Cofoundry to an existing site. Cofoundry database objects are namespaced under their own schema so there shouldn't be any issue with installing to an existing database. This example uses AutoFac as the DI framework. 

1. Open Visual Studio 2015 and create a new *ASP.NET Web Application* Project using the .Net 4.6.1 framework.

2. Choose the *Empty* project template add tick the box '*Add folders and core references for:  MVC*'. Untick any boxes relating to Authentication, Unit Tests and Windows Azure. 

3. Create an empty database in SQL Server.

4. Install the [Cofoundry.Web.Admin](https://www.nuget.org/packages/Cofoundry.Web.Admin/) Nuget package (pre-release)

5. Install the [Cofoundry.Plugins.DependencyInjection.Autofac.Web](https://www.nuget.org/packages/Cofoundry.Plugins.DependencyInjection.Autofac.Web) Nuget package (pre-release)

#### Configuring the site

The Nuget installation is intended to be unobtrusive to avoid causing conflicts with your existing configuration and settings. This means there are a few manual changes you'll need to make to your application to get up and running. 

1. Open your *Web.config* and add a connection string named 'Cofoundry' that points to the database you just created

```
<connectionStrings>
  <add name="Cofoundry" connectionString="Server=.\sqlexpress;Database=MyCofoundrySite;Integrated Security=True;MultipleActiveResultSets=True" providerName="System.Data.SqlClient" />
</connectionStrings>
```

2. Generate a [machine key](http://www.developerfusion.com/tools/generatemachinekey/) and replace the placeholder machineKey element.

3. Cofoundry will have added a couple more settings to the `appSettings` node in your Web.config file. Changing these aren't essential to running the site, but can be changed if you're using these features.

4. Amend or [create](https://www.asp.net/aspnet/overview/owin-and-katana/owin-startup-class-detection) your Startup.cs file to bootstrap Cofoundry:

```
using Cofoundry.Plugins.DependencyInjection.AutoFac.Web;
using Cofoundry.Web;
```
...
```
public class Startup
{
    public void Configuration(IAppBuilder app)
    {
        // A DI integration package must be run before the main Cofoundry registration.
        // To add your own dependency registrations, you can implement an IDependencyRegistration
        // or use the overload to provide additional configuration
        app.UseCofoundryAutoFacIntegration();

        // Register Cofoundry into the pipeline. As part of this process it also initializes 
        // MVC/WebApi and runs additional startup tasks.
        app.UseCofoundry();
    }
}
```
4. Remove the RouteConfig.cs and any configuration code in the `Global.asax` startup file. Cofoundry will register MVC/Web Api and run any extra startup tasks automatically, for more information on the startup process see *TODO: Not yet documented*.

5. Start the application and you will be greeted with the setup screen, use this to register an administrator account.
 
6. Congratulations, you've installed Cofoundry!
