Cofoundry uses the excellent [AutoMapper](http://automapper.org/) library to cut down on boilerplate code when mapping objects. As part of the Cofoundry website startup process we also register any AutoMapper [`Profile`](https://github.com/AutoMapper/AutoMapper/wiki/Configuration#profile-instances) classes you have created.

This makes it nice and easy to modularize your AutoMapper configuration. All you have to do is define the profile:

```csharp
public class MyEntityAutoMapProfile : Profile 
{
    protected override void Configure()
    {
        CreateMap<MyEntity, MyEntitySummary>();
        CreateMap<MyEntity, MyEntityDetails>();
    }
}
```