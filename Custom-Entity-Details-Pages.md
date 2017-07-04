A *Custom Entity Details Page* is a special *Page Type* that dynamically generates a website page for every custom entity using a url routing rule like *'{id}/{urlSlug}'*.

This is useful if you have a custom entity like blog posts or products where you want the advantages of having a dedicated custom entity type, but also have the advantages of the page templating and module system. 

The page template can have special sections defined that allow modules to be inserted for each of the dynamically generated pages. Let's illustrate this with an example:

## Blog Posts Example

Firstly we need to create a display model that will be used in the template.

```csharp
using Cofoundry.Domain;
using Cofoundry.Web;

public class BlogPostDetailsDisplayModel : ICustomEntityDetailsDisplayViewModel<BlogPostDataModel>
{
    public string PageTitle { get; set; }

    public PageMetaData MetaData { get; set; }

    public string Title { get; set; }

    public DateTime Date { get; set; }

    public string Author { get; set; }
}
```

A mapper class is also required to tell Cofoundry how to transform the raw custom entity data to this display model. The mapper supports constructor injection so this also give you the opportunity to include any extra data you might need in the view.

```csharp
public class BlogPostDetailsDetailsDisplayModelMapper 
    : ICustomEntityDetailsDisplayModelMapper<BlogPostDataModel, BlogPostDetailsDisplayModel>
{
    public BlogPostDetailsDisplayModel MapDetails(CustomEntityRenderDetails renderDetails, BlogPostDataModel dataModel)
    {
        var vm = new BlogPostDetailsDisplayModel();

        vm.MetaData = new PageMetaData();
        vm.MetaData.Description = dataModel.ShortDescription;
        vm.PageTitle = renderDetails.Title;
        vm.Title = renderDetails.Title;
        vm.Date = renderDetails.CreateDate;
        vm.Author = dataModel.Author;
        
        return vm;
    }
}
```


For the view we use an enhanced version of a *Page Template*, which must inherit from `CofoundryTemplatePage<ICustomEntityDetailsPageViewModel<TDisplayModel>>` in order to give us access to the Cofounrdy template helper and a strongly typed view model.

```
@inherits CofoundryTemplatePage<ICustomEntityDetailsPageViewModel<BlogPostDetailsDisplayModel>>
@using Cofoundry.Domain

@{
    Cofoundry.Template.UseDescription("Template for the blog post details page");
    var post = Model.CustomEntity.Model;
}

<div class="blog-content">
    <h1>@post.Title</h1>
    <h2>@post.Date by @post.Author</h2>

    <div class="blog-lead">

        @(Cofoundry.Template.CustomEntitySection("Lead")
            .AllowModuleType<RichTextDataModel>()
            .EmptyContentMinHeight(500))

    </div>

    <div class="blog-body">

        @(Cofoundry.Template.CustomEntitySection("Body")
            .AllowMultipleModules()
            .AllowModuleType<RawHtmlDataModel>()
            .EmptyContentMinHeight(500))

    </div>
</div>
```

## Adding the Page

The template will be automatically registered with Cofoundry when the application is published or restarted. The page can then be added to the website in the *Pages* section of the admin panel as you would a regular page, except you will now be able to change the page type to be *Custom Entity Details*.