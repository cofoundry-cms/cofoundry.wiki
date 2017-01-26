## MailSettings

- **Cofoundry:Mail:SendMode** Indicates whether emails should be sent and how. Uses the `MailSendMode` enum (LocalDrop, Send, SendToDebugAddress, DoNotSend)
- **Cofoundry:Mail:DebugEmailAddress** An email address to redirect all mail to when using MailSendMode.SendToDebugAddress
- **Cofoundry:Mail:DefaultFromAddress** The default address to send emails
- **Cofoundry:Mail:DefaultFromAddressDisplayName** Optionally the name to display with the default From Address

## SmtpMailSettings

- **Cofoundry:SmtpMail:DebugMailDropDirectory** The path to the folder to save mail to when using SendMode.LocalDrop. Defaults to ~/App_Data/Emails

## SiteUriResolverSettings

- **Cofoundry:SiteUrlResolver:SiteUrlRoot** The root url to use when resolving a relative to absolute url, e.g. 'http://www.cofoundry.org'. If this value is not defined then the default implementation will fall back to using the url from the request.

## FileSystemFileStorageSettings

- **Cofoundry:FileSystemFileStorage:FileRoot** The directory root in which to store files such as images, documents and file caches. The default value is "~/App_Data/Files/". `IPathResolver` is used to resolve this path so by default you should be able to use application relative and absolute file paths.

## AuthenticationSettings

- **Cofoundry:Authentication:NumHoursPasswordResetLinkValid** The number of hours a password reset link is valid for. Defaults to 16 hours.
- **Cofoundry:Authentication:MaxIPAttempts** The maximum number of failed login attempts allowed per IP address during the time window described by the MaxIPAttemptsBoundaryInMinutes property. The default value is 60 minutes.
- **Cofoundry:Authentication:MaxUsernameAttempts** The maximum number of failed login attempts allowed per username during the time window described by the MaxUsernameAttemptsBoundaryInMinutes property. The default value is 40 minutes.
- **Cofoundry:Authentication:MaxIPAttemptsBoundaryInMinutes** The time window to measure login attempts when testing for blocking by IP address. The default value is 40 minutes.
- **Cofoundry:Authentication:MaxUsernameAttemptsBoundaryInMinutes** The time window to measure login attempts when testing for blocking by username. The default value is 20 minutes.

## ContentSettings

- **Cofoundry:Content:AlwaysShowUnpublishedData** A developer setting which can be used to view unpublished versions of content without being logged into the administrator site.

## OptimizationSettings

- **Cofoundry:Optimization:RemoveWhitespaceFromHtml** Indicates whether to remove to remove whitespace from the html output or not. Defaults to false.
- **Cofoundry:Optimization:ForceBundling** By default css/js is only bundled in release mode, set this to true to override this behavior (only applicable when using the asp.net bundling system).

## AssemblyResourceProviderSettings

*These settings are intended to be used when working with the Cofoundry source code.*

- **Cofoundry:AssemblyResourceProvider:BypassEmbeddedContent** Use this to bypass resources embedded in assemblies and instead load them straight from the  file system. This is intended to be used when debugging the Cofoundry project to avoid having to re-start the project when embedded resources have been updated. False by default.
- **Cofoundry:AssemblyResourceProvider:EmbeddedContentPhysicalPathRootOverride** If bypassing embedded content, `MapPath` will be used to determine the folder root unless this override is specified. The assembly name is added to the path to make the folder root of the project with the resource in.

