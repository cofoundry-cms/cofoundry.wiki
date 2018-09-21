
## Admin Settings

- **Cofoundry:Admin:Disabled** Disables the admin panel, removing all routes from the routing table and disabling login.
- **Cofoundry:Admin:DirectoryName** The path to the admin panel. Defaults to "admin". Can only contain letters, numbers and dashes.

## AutoUpdateSettings

- **Cofoundry:AutoUpdate:IsDisabled** Disables the auto-update process entirely.
- **Cofoundry:AutoUpdate:ProcessLockTimeoutInSeconds** The amount of time before the process lock expires and allows another auto-update process to start. This is designed to prevent multiple auto-update processes running concurrently in multi-instance deployment scenarios. By default this is set to 10 minutes which should be more than enough time for the process to run, but you may wish to shorten/lengthen this depending on your needs.

## AuthenticationSettings

- **Cofoundry:Authentication:NumHoursPasswordResetLinkValid** The number of hours a password reset link is valid for. Defaults to 16 hours.
- **Cofoundry:Authentication:MaxIPAttempts** The maximum number of failed login attempts allowed per IP address during the time window described by the MaxIPAttemptsBoundaryInMinutes property. The default value is 60 minutes.
- **Cofoundry:Authentication:MaxUsernameAttempts** The maximum number of failed login attempts allowed per username during the time window described by the MaxUsernameAttemptsBoundaryInMinutes property. The default value is 40 minutes.
- **Cofoundry:Authentication:MaxIPAttemptsBoundaryInMinutes** The time window to measure login attempts when testing for blocking by IP address. The default value is 40 minutes.
- **Cofoundry:Authentication:MaxUsernameAttemptsBoundaryInMinutes** The time window to measure login attempts when testing for blocking by username. The default value is 20 minutes.
- **Cofoundry:Authentication:CookieNamepace** The text to use to namespace the auth cookie. The user area code will be appended to this to make the cookiename, e.g. "MyAppAuth_COF". By default the cookie namespace is created using characters from the entry assembly name of your application.

## ContentSettings

- **Cofoundry:Content:AlwaysShowUnpublishedData** A developer setting which can be used to view unpublished versions of content without being logged into the administrator site.

## DatabaseSettings

- **Cofoundry:Database:ConnectionString** The main connection string to the Cofoundry database.

## DebugSettings

- **Cofoundry:Debug:DisableRobotsTxt** Disables the dynamic robots.txt file and instead serves up a file that disallows all.
 
- **Cofoundry:Debug:DeveloperExceptionPageMode** Used to indicate whether the application should show the developer exception page with full exception details or not. By default this is set to "DevelopmentOnly"; other values include "On" or "Off".

*The following settings are intended to be used when working with the Cofoundry source code.*

- **Cofoundry:Debug:UseUncompressedResources** By default Cofoundry will try and load minified css/js files, but this can be overriden for debugging purposes and an uncompressed version will try and be located first.
- **Cofoundry:Debug:BypassEmbeddedContent** Use this to bypass resources embedded in assemblies and instead load them straight from the  file system. This is intended to be used when debugging the Cofoundry project to avoid having to re-start the project when embedded resources have been updated. False by default.
- **Cofoundry:Debug:EmbeddedContentPhysicalPathRootOverride** If bypassing embedded content, `MapPath` will be used to determine the folder root unless this override is specified. The assembly name is added to the path to make the folder root of the project with the resource in.
## FileSystemFileStorageSettings

- **Cofoundry:FileSystemFileStorage:FileRoot** The directory root in which to store files such as images, documents and file caches. The default value is "~/App_Data/Files/". `IPathResolver` is used to resolve this path so by default you should be able to use application relative and absolute file paths.

## MailSettings

- **Cofoundry:Mail:SendMode** Indicates whether emails should be sent and how. Uses the `MailSendMode` enum (LocalDrop, Send, SendToDebugAddress, DoNotSend)
- **Cofoundry:Mail:DebugEmailAddress** An email address to redirect all mail to when using MailSendMode.SendToDebugAddress
- **Cofoundry:Mail:DefaultFromAddress** The default address to send emails
- **Cofoundry:Mail:DefaultFromAddressDisplayName** Optionally the name to display with the default From Address
- **Cofoundry:Mail:MailDropDirectory** The path to the folder to save mail to when using SendMode.LocalDrop. Defaults to ~/App_Data/Emails

## SiteUrlResolverSettings

- **Cofoundry:SiteUrlResolver:SiteUrlRoot** The root url to use when resolving a relative to absolute url, e.g. 'http://www.cofoundry.org'. If this value is not defined then the default implementation will fall back to using the url from the request.

## StaticFilesSettings

- **Cofoundry:StaticFiles:MaxAge** The default max-age to use for the cache control header. The default value is 1 year. General advice here for a maximum is 1 year.
- **Cofoundry:StaticFiles:CacheMode** The type of caching rule to use when adding caching headers. This defaults to StaticFileCacheMode.OnlyVersionedFiles which only sets caching headers for files using the "v" querystring parameter convention.


