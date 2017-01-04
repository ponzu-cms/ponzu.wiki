### Editor
All types that implement the editor.Editable interface can be edited from within the CMS. The main method in the interface is `MarshalEditor() ([]byte, error)`, which details how a type should be presented for editing. The MarshalEditor is written automatically when users run the `generate` command using the CLI. See more about MarshallEditor and the Editable interface here: https://godoc.org/github.com/ponzu-cms/ponzu/management/editor#Editable

Types that implement the editor.Mergeable interface will have an additional set of buttons / controls on their editor view. These are to provide Admins with the ability to merge a ‘Pending’ item (an api.Externalable item, that was created via API request), into the ‘Public’ set. See more about the Mergeable interface here: https://godoc.org/github.com/ponzu-cms/ponzu/management/editor#Mergeable

There are several functions in the `editor` package to create a form and fields to create or edit content. See the full list and examples here: https://godoc.org/github.com/ponzu-cms/ponzu/management/editor
