Cofoundry has content management features that let you create and manage your website pages dynamically using templates. Multiple pages can be created from a single template, and each template can have multiple sections of modular content that makes content editing flexible yet manageable.

## Page Templates Files

![Page Templates](images/PageTemplates.png)

A page template is a normal razor cshtml file and you can use everything that you would normally use with a normal razor view file such as layout pages, partials and child actions. The main difference is that a template should inherit from a specific base class by including `@inherits CofoundryTemplatePage<IPageViewModel>` at the top of the file. This will give you access to the [Cofoundry view helper](Cofoundry-View-Helper) and some template specific features such as the ability to define sections.

#### Template Location

Templates can be located in one of two places:

- /Cofoundry/PageTemplates/
- /Views/PageTemplates/

This depends on whether you want to keep Cofoundry content in it's own folder or use the standard View folder convention.

#### File Naming

There's no file naming convention so it's up to you, however the display name of the template is taken from the file name though so keep that in mind. When creating the display name the leading underscore is removed and the name is humanized using `TextFormatter.PascalCaseToSentence()`.

## Creating a Section

Each template can have multiple **Sections**, which define areas where dynamic content can be added. Each section can contain 0 or more modules, these are essentially customizable pieces of content that could be as simple as a single line of text or more complicated like an image gallery. Here's a simple example of a section definition:

```
<div>
    @Cofoundry.Template.Section("Body")
</div>
```

This will define a section named *Body* that:

- Can have 0 or 1 module
- Has no restrictions on which module types can be added
 
Additional options can be added using the fluent section builder. Here's a more complex example:

```
<div>
    @(Cofoundry.Template.Section("LeadText")
        .AllowMultipleModules()
        .AllowModuleType<PlainTextDataModel>()
        .AllowModuleType<RichTextDataModel>())
</div>
```
This will define a section named *Lead Text* that:

- Can have an unlimited number of modules added
- Can only use the *Plain Text* and *Rich Text* module types

#### Page Module Types

There are a handful of module types included by default, but it's also easy to create your own, it requires only a poco data model and a razor view file. For more information see the [Page Module Types](Page-Module-Types) documentation.

## Initializing the Template

Templates are added and updated on startup, which will run once your application has been deployed. To trigger this process in development you'll need to restart your debugging session.