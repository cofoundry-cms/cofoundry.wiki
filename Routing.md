## Dynamic Page Routing

Cofoundry has content management features that let you create and manage your website pages dynamically using templates.

For more information about dynamic page routing see the [Pages documentation](Pages)

## Rule Base Routing

Cofoundry also supports traditional rule based routing so you can use regular MVC controllers and actions as normal, however to support dynamic pages Cofoundry has to control the registration of routes. To register your rule based routes you should implement an `IRouteRegistration` class, which will automatically be picked up by the Dependency Injector system and injected into the Cofoundry route registration at the right time.

#### Example IRouteRegistration

Here is an example `IRouteRegistration` class:

```csharp
public class RouteRegistration : IRouteRegistration
{
    public void RegisterRoutes(RouteCollection routes)
    {
        routes.MapRoute(
            name: "Default",
            url: "{controller}/{action}/{id}",
            defaults: new { controller = "Home", action = "Index", id = UrlParameter.Optional }
        );
    }
}
```

You can have multiple registration classes (in advanced scenarios you may wish to modularize your application).

## Attribute Routing

MVC and WebApi attribute routing is supported and this is set up for you during the startup process, so if you prefer to use attribute routing then just use that as normal.