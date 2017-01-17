A *Page Module Type* represents a type of content that can be inserted into a section of a *page template* such as *Image*, *Plain Text* or *Raw Html*. Cofoundry includes some common types built in, but you can easily create your own custom types to represent more bespoke concepts, this gives you fine grained control over the data and markup building blocks that end users can use to create content on your website.

## Cofoundry Page Module Types

- **Document:** A simple link to download a document asset
- **HorizontalLine:** A horizontal line indicating a thematic break in content
- **Image:** Displays a single image asset, optionally wrapped in a link
- **PlainText:** Multiple lines of simple text 
- **Quotation:** Quotation with optional citation and title 
- **RawHtml:** Html text with full HTML editing
- **RichText:** Text entry with simple formatting like headings and lists
- **RichTextWithMedia:** Text entry with simple formatting and image/video media functionality
- **SingleLine:** A single line of text, no formatting
- **TextList:** A list of text items
- **VimeoVideo:** An embedded a Vimeo video
- **YouTubeVideo:** An embedded YouTube video

## Creating A Page Module Type

Creating a basic page module type is pretty simple, it just requires two files, a data model and a view file. Additional features allow you to customize the display model mapping process and have more control over the model that is sent to the view file.

Cofoundry page module types are created using the same process, so as well as the examples listed here you can [view the code](https://github.com/cofoundry-cms/cofoundry/tree/master/src/Cofoundry.Web/PageModules) and use it as a reference.

### Simple Example

Here's a simple two-file example, where the data model has two text properties which use data annotations to help describe the data. Cofoundry uses this property data to automatically generate a data entry form so you don't have to.

**MyContentDataModel.cs**
```csharp
using Cofoundry.Domain;
using System.ComponentModel.DataAnnotations;

public class MyCustomDataModel : IPageModuleDataModel, IPageModuleDisplayModel
{
    [MaxLength(1000)]
    [Required]
    public string Title { get; set; }

    [MultiLineText]
    public string Description { get; set; }
}
```

**MyContent.cshtml**
```
@inherits CofoundryPageModule<MyCustomDataModel>
@using Cofoundry.Web

@{
    Cofoundry.Module.UseDescription("This is the description that shows up in the page module type selection UI");
    Layout = null;
}

<h2>@Model.Title</h2>
<p>@Model.Description</p>
```

### File Location

- The default convention is to place page modules in *'Cofoundry\PageModules'* and then each module inside a child folder named using the module name e.g. 'Cofoundry\PageModules\ProductCarousel\'
- Additionally the root folder can also be *'Views\PageModules'* or simply *'PageModules'* in the root of the application
- You can add other custom locations by implementing a class that inherits from `IPageModuleViewLocationRegistration`

### Registration

Like *Page Templates*, *Page Module Types* are automatically scanned and added at startup.

### DataModel DataAnnotations

Most existing data annotations like `[Required]`, `[MaxLength(10)]` and `[Display(Name="Title")]` should work as expected, but there are also some Cofoundry specific annotations like `[Image]` and `[CustomEntityCollection]`. You can also create your own, or implement an `IModelMetaDataDecorator` to add additional metadata to an existing attribute.

For more information see [Data Model Annotations](Data-Model-Annotations)





