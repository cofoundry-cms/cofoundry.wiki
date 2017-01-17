Rather than piggyback on to the Asp.Net HtmlHelpr, Cofoundry has it's own razor view helper that you can use to access Cofoundry features from any view that inherits from `CofoundryPage` or `CofoundryPage<TModel>`. This keeps Cofoundry functionality from conflicting with other libraries. 

The helper is available by using `@Cofoundry`, for example:

```
@inherits CofoundryPage<MyTestViewModel>
@using Cofoundry.Domain

<div>
    <img src="@Cofoundry.Routing.ImageAsset(Model.HeaderImageAsset, 400, 300)">
</div>

@if (Cofoundry.CurrentUser.IsLoggedIn)
{
    <h2>Welcome @Cofoundry.CurrentUser.User.FirstName</h2>
}

```

## Helpers

- **@Cofoundry.Routing:** Helpers for generating links to Cofoundry content
- **@Cofoundry.Settings:** Helper for accessing configuration settings from a view
- **@Cofoundry.CurrentUser:** Helpers for accessing information about the currently logged in user
- **@Cofoundry.UI:** Helper for accessing Cofoundry UI controls.
- **@Cofoundry.Js:** Helper for working with javascript from .net code
- **@Cofoundry.Sanitizer:** Helper for sanitizing html before it output to the page. You'd typically want to use this when rendering out user inputted data which may be vulnerable to XSS attacks.
- **@Cofoundry.Html:** Miscellaneous helper functions to make working work html views easier.