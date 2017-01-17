There are a few places in Cofoundry that auto-generate data entry forms from annotated POCO data models, such as [Page Module Types](Page Module Types) and [Custom Entities](Custom-Entities).  
## Primitive Types

Primitive types such as `string` and `int` will be given a basic editor that corresponds with their type, which can be overridden by adding a data annotation, for example a `string` property automatically generates a single line text input, but you can use the `[MultiLineText]` attribute to turn this into a textarea.

## .Net DataAnnotations

Most of the standard .Net DataAnnotations data annotations like `[Required]`, `[MaxLength(10)]` and `[Display(Name="Title")]` should work as expected. 

Models are always validated on the server, and most of these annotations will have client-side validation equivalents 

## Built-in Cofoundry Attributes

Cofoundry has a range of built in data annotations that either enhance existing types or compliment Cofoundry entities like images and documents. 

- **Image:** Allows a user to pick an image asset from the image library, optionally constrained by size or tags. Designed to be applied to an `int` property.
- **ImageCollection:** Allows a user to pick multiple image assets from the image library, optionally constrained by size or tags. Designed to be applied to an `int[]` property.
- **Document:** Allows a user to pick a document asset from the  library, optionally constrained by tags. Designed to be applied to an `int` property. 
- **Html:** Allows rich html input. Optionally you can customize the toolbars displayed in the editor. 
- **MultiLineText:** Allows a user to input text into a large multi-line text input
- **CustomEntity:** Allows a user to pick a single custom entity of a specific type
- **CustomEntityCollection:** Allows a user to pick multiple custom entities of a specific type, which can optionally have 'drag and drop' ordering. Designed to be applied to an `int[]` property.
- **CustomEntityMultiTypeCollection:** Allows a user to pick multiple custom entities from a range of types, which can optionally have 'drag and drop' ordering. Designed to be applied to an `int[]` property.
- **Vimeo:** Allows the user to enter a vimeo video url or id and edit the title/description. Designed to be used with properties of type `VimeoVideo`
- **Color:** Display a color picker field and validates a hexidecimal color value
- **Date:** Used to decorate a DateTime field and provide a UI hint to the admin interface to display a date picker field

## Creating Your Own Attributes

You can create your own attributes, but to get UI integration you'll need to to be familiar with Angular.js. We're not quite ready to document the Angular UI process just yet, but if you're interested you can see some examples of UI components on [github](https://github.com/cofoundry-cms/cofoundry/tree/master/src/Cofoundry.Web.Admin/Admin/Modules/Shared/Js/UIComponents)

TODO: Document admin UI development

When creating your annotations you should implement `IMetadataAttribute` and add any additional data you want to send to the angular client to the `AdditionalValues` collection. These will be rendered into your control with the 'cms-' prefix.

You can also add additional metadata to an existing attribute by creating an attribute class that implements `IModelMetaDataDecorator` 
