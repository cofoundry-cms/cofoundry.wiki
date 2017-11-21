*While Cofoundry does support localized sites, this area has been a little neglected while we work on other core features, therefore the development experience isn't as polished as we'd like and the fundamentals may change at a later date when we look at this area in detail.*

## Active Locales

To make use of the locale system, you'll first need to set the `IsActive` flag to true for the locales you want to use in the `Cofoundry.Locale` database table.

Active locales are cached so you'll need to restart the application or break the cache to see the changes.

#### Assigning Locales

The locale system only comes into play when you have more than one active locale. With more than one active you'll find that when creating pages and custom entities you'll be able to select a locale.

#### Locale Routing

**This relates to a previous version of Cofoundry. See [issue 43 for more info](https://github.com/cofoundry-cms/cofoundry/issues/43)**

To route to a page with a specific locale, use the format '/{IETFLanguageTag}/{page-route}', e.g. '/en-CA/about'. 

If you're using the dynamic page system then the thread culture will automatically be set (using `ICultureContextService`). If you're using your own routing you'll have to set this manually (see `PagesController` for how we do this).