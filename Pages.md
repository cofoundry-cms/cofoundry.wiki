Cofoundry has content management features that let you create and manage your website pages dynamically. Pages use a flexible templating system that augments standard asp.net razor view files with modular content regions to provide you with fine grained control over your code and content.

To learn more about creating templates see the [page templates documentation](Page-Templates).

## Website Structure

![Website structure](images/PageTreeDiagram.png)

Pages and directories are created and managed admin panel in the pages/directories sections.

#### Directories

All pages need to be parented to a directory and for most pages this will be the root directory. Directories aren't navigable and you'll need a page at the directory root if you want to display anything at the directory root.

#### Pages

Pages are pretty self explanatory. Each page uses a template which defines the sections of content that users can edit. Guidance on editing content is in the next section of this document.

#### Custom Entities

Pages are great for creating content represented by a single page (e.g a home page, about page or contact page), but for data used in multiple pages or as listable content (e.g. blog posts, products or store locations) you're better off creating a [Custom Entity](Custom-Entities).

A special [Custom Entity Details](Custom-Entity-Details-Pages) page type can be used to display a page for each custom entity type using a configurable routing rule. Check out the [documentation](Custom-Entity-Details-Pages) for more information.

## Editing Content

TODO: 

- How to create WebDirectories & Pages
- Editing Pages using the visual editor




