A *Page Module Type* represents a type of content that can be inserted into a section of a *page template* such as *Image*, *Plain Text* or *Raw Html*. Cofoundry includes some common types built in, but you can easily create your own custom types to represent more bespoke concepts, this gives you fine grained control over the data and markup building blocks that end users can use to create content on your website.

## Built-in Page Module Types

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

## Custom Page Module Types

Creating a basic page module type is pretty simple, it just requires two files, a data model and a view file. Additional features allow you to customize the display model mapping process and have more control over the model that is sent to the view file.

Cofoundry page module types are created using the same process, so as well as the examples listed here you can [view the code](https://github.com/cofoundry-cms/cofoundry/tree/master/src/Cofoundry.Web/PageModules) and use it as a reference, or we also have a [sample project](https://github.com/cofoundry-cms/Cofoundry.Samples.PageModules/) that is filled with page module type examples.

### Simple Example

Here's a simple two-file example, where the data model has two text properties which use data annotations to help describe the data. Cofoundry uses this property data to automatically generate a data entry form so you don't have to.

**MyContentDataModel.cs**
```csharp
using Cofoundry.Domain;
using System.ComponentModel.DataAnnotations;

/// <summary>
/// The data model defines the raw data saved to the database. In this
/// simple scenario this class also represents the display model used
/// in the view
/// </summary>
public class MyContentDataModel : IPageModuleDataModel, IPageModuleDisplayModel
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
@inherits CofoundryPageModule<MyContentDataModel>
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

### Customizing the Display Model

Occasionally you might want to include extra data in your view or transform your data model in some way before rendering it. This is particularly important when including references to other entities like images and you want to include them in your display model.

To allow for this Cofoundry lets you define a separate display model and mapping class that handles the transformation. Let's beef up our simple example with a couple of extra properties and create a new display model:

**MyContentDataModel.cs**
```csharp
using Cofoundry.Domain;
using System.ComponentModel.DataAnnotations;

/// <summary>
/// The data model defines the raw data saved to the database.
/// </summary>
public class MyContentDataModel : IPageModuleDataModel
{
    [MaxLength(1000)]
    [Required]
    public string Title { get; set; }

    [Html(HtmlToolbarPreset.BasicFormatting)]
    public string Description { get; set; }

    [Image]
    public int ThumbnailImageAssetId { get; set; }
}
```

**MyContentDisplayModel.cs**
```csharp
using Cofoundry.Domain;

/// <summary>
/// The display model is the model that is passed through to the view
/// </summary>
public class MyContentDisplayModel : IPageModuleDisplayModel
{
    public string Title { get; set; }

    public HtmlString Description { get; set; }

    public ImageAssetRenderDetails ThumbnailImageAsset { get; set; }
}
```

**MyContentDisplayModelMapper.cs**
```csharp
using Cofoundry.Domain;
using Cofoundry.Core;

/// <summary>
/// The mapper supports DI which gives you flexibility in what data
/// you want to include in the display model and how you want to 
/// map it. Mapping is done in batch to improve performance when 
/// the same module type is used multiple times on a page
/// </summary>
public class MyContentDisplayModelMapper : IPageModuleDisplayModelMapper<MyContentDataModel>
{
    private IImageAssetRepository _imageAssetRepository;

    public MyContentDisplayModelMapper(
        IImageAssetRepository imageAssetRepository
        )
    {
        _imageAssetRepository = imageAssetRepository;
    }

    public IEnumerable<PageModuleDisplayModelMapperOutput> Map(
        IEnumerable<PageModuleDisplayModelMapperInput<MyContentDataModel>> inputs, 
        WorkFlowStatusQuery workflowStatus
        )
    {
        var allImageAssetIds = inputs.Select(i => i.DataModel.ThumbnailImageAssetId);
        var images = _imageAssetRepository.GetImageAssetRenderDetailsByIdRange(allImageAssetIds);

        foreach (var input in inputs)
        {
            var output = new MyContentDisplayModel(); ;
            output.Title = input.DataModel.Title;
            output.Description = new HtmlString(input.DataModel.Description);
            output.ThumbnailImageAsset = images.GetOrDefault(input.DataModel.ThumbnailImageAssetId);

            yield return input.CreateOutput(output);
        }
    }
}
```

**MyContent.cshtml**
```
@inherits CofoundryPageModule<MyContentDisplayModel>
@using Cofoundry.Web

@{
    Cofoundry.Module.UseDescription("This is the description that shows up in the page module type selection UI");
    Layout = null;
}

<img src="@Cofoundry.Routing.ImageAsset(Model.ThumbnailImageAsset)">
<h2>@Model.Title</h2>
@Cofoundry.Sanitizer.Sanitize(Model.Description)
```

## Bonus Extras

- **List Context:** Implement `IListablePageModuleDisplayModel` on your display model if your module will appear in a list. This provides you with more information about where the module is positioned in the list.
- **AutoMapperPageModuleDisplayModelMapper:** Your display model mapper can use `AutoMapperPageModuleDisplayModelMapper` as a base class if it just requires AutoMapper mapping.

## What's Happening Under The Hood

Whilst most Cofoundry entities such as Pages, Users and Images are backed by *structured data* (relational sql tables), page module data is stored as *unstructured data* (serialized json). This helps us strike a balance between speed, integrity and flexibility. For page modules we sacrifice a little of this speed and data integrity to provide super flexibility, but we do have some measures in place to mitigate the downsides such as caching, batch lookups and dependency logging.

TODO: Document `EntityDependencyAttribute` and `EntityDependencyCollectionAttribute`



