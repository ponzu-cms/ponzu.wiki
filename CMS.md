### Editor
All types that implement the editor.Editable interface can be edited from within the CMS. The main method in the interface is `MarshalEditor() ([]byte, error)`, which details how a type should be presented for editing. The MarshalEditor is written automatically when users run the `generate` command using the CLI. See more about MarshallEditor and the Editable interface here: https://godoc.org/github.com/ponzu-cms/ponzu/management/editor#Editable

Types that implement the editor.Mergeable interface will have an additional set of buttons / controls on their editor view. These are to provide Admins with the ability to merge a ‘Pending’ item (an api.Externalable item, that was created via API request), into the ‘Public’ set. See more about the Mergeable interface here: https://godoc.org/github.com/ponzu-cms/ponzu/management/editor#Mergeable

There are several functions in the `editor` package to create a form and fields to create or edit content. See the full list and examples here: https://godoc.org/github.com/ponzu-cms/ponzu/management/editor

### Content
Proper content files in the `/content` directory either created manually or by running the `generate` command (see [generate](https://github.com/ponzu-cms/ponzu/wiki/CLI#generate-or-g-gen)) will be displayed in the CMS for admins to create or edit. Content is the core of Ponzu, and you can do a lot with your content types. Content types are very extensible with the interfaces provided by Ponzu packages. Here is an incomplete list of these interfaces to get you started:
- api.Externalable [docs](https://godoc.org/github.com/ponzu-cms/ponzu/system/api#Externalable)
 - Allow external clients to send content of the implementer's type
- api.Trustable [docs](https://godoc.org/github.com/ponzu-cms/ponzu/system/api#Trustable)
 - Automatically approve content submitted from an external client
- item.Pushable [docs](https://godoc.org/github.com/ponzu-cms/ponzu/system/item#Pushable)
 - State which referenced resources should be pushed via HTTP/2 Server Push (if it's available) 
- item.Hookable [docs](https://godoc.org/github.com/ponzu-cms/ponzu/system/item#Hookable)
 - Hook into different lifecycles of content - before and after: save, delete, approve, reject
- editor.Mergeable [docs](https://godoc.org/github.com/ponzu-cms/ponzu/system/management/editor#Mergeable)
 - Merge pending externally sent content into the public set
- editor.Editable [docs](https://godoc.org/github.com/ponzu-cms/ponzu/system/management/editor#Editable)
 - State the layout / UI of a content type to be created or edited by admins in the CMS

### Admins
Manage the administrators of your Ponzu CMS - add and delete admins to enable multiple logins for your organization.

### Configuration 
Change the settings, update the domain name, invalidate cache, etc.
 
**Note:** The configuration itself implements editor.Editable, so use it as an example if you are creating an addon or interested in creating more custom content types. [![](https://img.shields.io/badge/godoc-reference-blue.svg?style=flat-square)](https://godoc.org/github.com/ponzu-cms/ponzu/system/admin/config)