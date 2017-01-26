*NB: When we move Cofoundry to Asp.Net Core we will have to make changes to the bundling system, however bundled packages will still be supported in some way in order support bundled assets from plugins.*

Cofoundry registers bundles dynamically at startup. The feature is mainly designed to allow plugin developers to integrate bundles in a modular way, but if you're using the Asp.Net bundling and minification tools you can take advantage of this feature to make registration simple.

To register your bundles simply create a class that inherit from `IBundleRegistration` and implement it. The `RegisterBundles` method provides you the regular `BundleCollection` that you're used to registering against.


```csharp
public class BundleRegistration : IBundleRegistration
{
    public void RegisterBundles(BundleCollection bundles)
    {
        bundles.Add(new ScriptBundle("~/Content/bundles/scripts")
            .Include("~/Content/js/bootstrap.min.js")
            );

        bundles.Add(new StyleBundle("~/Content/bundles/css")
            .Include("~/Content/css/bootstrap.min.css")
            .Include("~/Content/css/style.css")
            );
    }
}
```

## Bundle Settings

- **Cofoundry:Optimization:ForceBundling** By default css/js is only bundled in release mode, set this to true to override this behavior (only applicable when using the asp.net bundling system).