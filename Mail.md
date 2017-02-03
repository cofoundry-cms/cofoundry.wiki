Cofoundry includes a mail service abstraction that makes it easy to create and send email from anywhere in your application.

By default email is sent directly via the .Net SMTP service, but you can use plugins to change this behavior and scale your mail solution as your application demands it.

Currently Available Plugins:

- **[QueuedMail](https://github.com/cofoundry-cms/Cofoundry.Plugins.QueuedMail):** Queues mail for dispatching via a background service, supporting retries and queue management.

## Mail Templates

In order to send an email you first need to create a mail template. A mail template comprises of a .net class implementing `IMailTemplate` and a pair of accompanying view files, one for the html template and one for the plain text fallback.

Here's an example:

**ExampleNotificationMailTemplate.cs**
```csharp
using Cofoundry.Core.Mail;

public class ExampleNotificationMailTemplate : IMailTemplate
{
    /// <summary>
    /// We need to specify the path and name of the mail template view
    /// file. The convention is to exclude the part of the file name 
    /// that indicates the template type and the file extension
    /// </summary>
    public string ViewFile
    {
        get
        {
            return "~/Views/EmailTemplates/ExampleNotificationMailTemplate";
        }
    }

    /// <summary>
    /// All templates require a subject
    /// </summary>
    public string Subject
    {
        get
        {
            return "New Contact Request";
        }
    }

    /// <summary>
    /// We can include any additional data that we
    /// want to render in the template file as properties
    /// in this class
    /// </summary>
    public string Message { get; set; }
}
```

**ExampleNotificationMailTemplate_Html.cshtml**

Note that the html template file should have the **'_Html'** postfix

```html
@inherits EmailTemplateBase<ExampleNotificationMailTemplate>
@using Cofoundry.Core.Mail

@{
    Layout = "/Views/EmailTemplates/OptionalLayoutFile_Html.cshtml";
}

<h2>Hi there</h2>

<p>
    @Model.Message 
</p>

<p>
    Thanks,<br />
    Cofoundry
</p>
```

**ExampleNotificationMailTemplate_Text.cshtml**

Note that the plain text template file should have the **'_Text'** postfix

```csharp
@inherits EmailTemplateBase<ExampleNotificationMailTemplate>
@using Cofoundry.Core.Mail

@{
    Layout = "/Views/EmailTemplates/OptionalLayoutFile_Text.cshtml";
}

Hi there

@Model.Message 

Thanks,
Cofoundry
```

#### Template Rendering

Templates are currently rendered using [RazorEngine](http://antaris.github.io/RazorEngine/), which give us the important benefit of being able to render razor templates outside of an http request. Unfortunately this means that many MVC specific APIs are not available. The Cofoundry `EmailTemplateBase` includes a couple of extra helpers to bridge this gap.

As we move to Asp.Net Core and then to .Net Core we might be able to improve the templating process by taking advantage of a more pluggable razor implementation.

#### File Placement

Where you place your template files is up to you, but here's two suggested scenarios:

**Simple**

Place your IMailTemplate code files with your models or domain and place your template files in your views directory. For an example of this see  [Cofoundry.Samples.SimpleSite](https://github.com/cofoundry-cms/Cofoundry.Samples.SimpleSite)

**In a separate project**

If you have a separate project for your domain or want to keep all your template classes and views together in one place you can do so, but to keep views in a separate assembly you'll need to mark them as embedded resources and you'll need to tell Cofoundry that you have embedded resources in your application by including a class that implements `IAssemblyResourceRegistration`. [Cofoundry itself](https://github.com/cofoundry-cms/cofoundry/tree/master/src/Cofoundry.Domain) is a good example of this.

## Sending Mail

Sending mail is pretty straightforward. Simple new up an instance of your template, populate the data and use `IMailService` to send it:

```csharp
using Cofoundry.Core.Mail;

public class MailExample
{
    private readonly IMailService _mailService;

    public MailExample(IMailService mailService)
    {
        _mailService = mailService;
    }

    public Task SendMail()
    {
        var template = new ExampleNotificationMailTemplate();
        template.Message = "Wibble, wibble";

        return _mailService.SendAsync("hq@cofoundry.org", template);
    }
}
```

Note that by default *SendMode* setting is set to *LocalDrop* to prevent accidentally sending out emails when debugging. In a production scenario you'll want to change the setting to *Send*. I.e. in your config transform for production:

```xml
<?xml version="1.0" encoding="utf-8"?>
<configuration xmlns:xdt="http://schemas.microsoft.com/XML-Document-Transform">

  <appSettings>
  
    <add key="Cofoundry:Mail:SendMode" value="Send" xdt:Transform="Replace" xdt:Locator="Match(key)"/>
    
  </appSettings>
  
</configuration>
```

#### From Addresses

You can set the default from address using the **Cofoundry:Mail:DefaultFromAddress** application setting in your config file.

Alternatively you can inherit from `IMailTemplateWithCustomFromAddress` in your template file to specify a custom from address rather than using the site-wide default.

## MailSettings

The following mail settings are available:

- **Cofoundry:Mail:SendMode** Indicates whether emails should be sent and how. Uses the `MailSendMode` enum (LocalDrop, Send, SendToDebugAddress, DoNotSend)
- **Cofoundry:Mail:DebugEmailAddress** An email address to redirect all mail to when using MailSendMode.SendToDebugAddress
- **Cofoundry:Mail:DefaultFromAddress** The default address to send emails
- **Cofoundry:Mail:DefaultFromAddressDisplayName** Optionally the name to display with the default From Address

Additionally the default SmtpMailClient uses the following settings:

- **Cofoundry:SmtpMail:DebugMailDropDirectory** The path to the folder to save mail to when using SendMode.LocalDrop. Defaults to ~/App_Data/Emails


