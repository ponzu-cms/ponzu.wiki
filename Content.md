[![](https://img.shields.io/badge/godoc-reference-blue.svg?style=flat-square)](https://godoc.org/github.com/ponzu-cms/ponzu/system/item)

Nearly everything you work on inside Ponzu is inside content files on the content types you create. 

All content managed by the CMS and exposed via the API is considered an "item", and thus should embed the `system/item.Item` type. There are many benefits to this, such as becoming automatically sortable by time, and being given default methods that are useful inside and out of the CMS. All content types that are created by the `generate` command via Ponzu CLI will embed Item. 

The `item` package has a number of useful interfaces, which make it simple to add functionality to all content types and other types that embed Item. 

The `editor` package has the Editable interface, which allows types to create an editor for their fields within the CMS. Additionally, there is a helper function `editor.Form` which simplifies defining the editor's input layout and input types using `editor.Input` and various other functions to make HTML input elements like Select, Checkbox, Richtext, Textarea and more.

The `api` package has interfaces including `api.Externalable` and `api.Mergeable` which make it trivial to accept and approve or reject content submitted from 3rd parties (POST from HTML forms, mobile clients, etc).

## Item Interfaces

### [item.Sortable](https://godoc.org/github.com/ponzu-cms/ponzu/system/item#Sortable)
Sortable enables items to be sorted by time, as per the sort.Interface interface. Sortable is implemented by Item by default.


### [item.Hookable](https://godoc.org/github.com/ponzu-cms/ponzu/system/item#Hookable)
Hookable rovides lifecycle hooks into the http handlers which manage Save, Delete, Approve, and Reject routines 
All methods in its set take an `http.ResponseWriter, *http.Request` and return an `error`: `BeforeAPICreate`, `AfterAPICreate`, `BeforeApprove`, `AfterApprove`, `BeforeReject`, `AfterReject`, `BeforeSave`, `AfterSave`, `BeforeDelete`, `AfterDelete`, `BeforeAPIDelete`, `AfterAPIDelete`, `BeforeAPIUpdate`, `AfterAPIUpdate`, `BeforeAdminCreate`, `AfterAdminCreate`, `BeforeAdminUpdate`, `AfterAdminUpdate`, `BeforeAdminDelete`, `AfterAdminDelete`
Hookable is implemented by Item by default as no-ops which are expected to be overridden. 

Note: returning an error from any of these `Hookable` methods will end the request, causing it to halt immediately after the hook. For example, returning an `error` from `BeforeDelete` will result in the content being kept in the database. The same logic applies to all of these interface methods that return an error - the error defines the behavior.

### [item.Hideable](https://godoc.org/github.com/ponzu-cms/ponzu/system/item#Hideable)
Hideable tells an API handler that data of this type shouldn’t be exposed outside the system. Hideable types cannot be used as references (relations in Content types).
The `Hide` method, the only method in Hideable, takes an `http.ResponseWriter, *http.Request` and returns an `error`. A special error in the `items` package, `ErrAllowHiddenItem` can be returned as the error from Hide to instruct handlers to show hidden content in specific cases.


### [item.Pushable](https://godoc.org/github.com/ponzu-cms/ponzu/system/item#Pushable)
Pushable, if supported by the client, can tell a handler which resources it would like to have "pushed" preemptively to the client. This saves follow-on roundtrip requests for other items which are referenced by the Pushable item. 
The `Push` method, the only method in Pushable, must return a `[]string` containing the `json` field tags of the referenced items within the type. See examples here: https://godoc.org/github.com/ponzu-cms/ponzu/system/item#Pushable


### [item.Omittable](https://godoc.org/github.com/ponzu-cms/ponzu/system/item#Omittable)
Omittable tells a content API handler to keep certain fields from being exposed through the JSON response. It's single method, `Omit` takes no arguments and returns a `[]string` which must be made up of the JSON struct tags for the type containing fields to be omitted.


### [item.Sluggable](https://godoc.org/github.com/ponzu-cms/ponzu/system/item#Sluggable)
Sluggable makes a struct locatable by URL with it's own path. As an Item implementing Sluggable, slugs may overlap. If this is an issue, make your content struct (or one which embeds Item) implement Sluggable and it will override the slug created by Item's `SetSlug` method with your own.
It is not recommended to override `SetSlug`, but rather the `String` method on your content struct, which will have a similar, more predictable effect.
Sluggable is implemented by Item by default.


### [item.Identifiable](https://godoc.org/github.com/ponzu-cms/ponzu/system/item#Identifiable)
Identifiable enables a struct to have its ID set/get. Typically this is done to set an ID to -1 indicating it is new for DB inserts, since by default a newly initialized struct would have an ID of 0, the int zero-value, and BoltDB's starting key per bucket is 0, thus overwriting the first record.
Most notable, Identifiable’s `String` method is used to set a meaningful display name for an Item. `String` is called by default in the Admin dashboard to show the Items of certain types, and in the default creation of an Item’s slug.
Identifiable is implemented by Item by default.


## Editor Interfaces

### [editor.Editable](https://godoc.org/github.com/ponzu-cms/ponzu/management/editor#Editable)
Editable determines what `[]bytes` are rendered inside the editor page. Use Edtiable on anything inside your CMS that you want to provide configuration, editable fields, or any HTML/markup to display to an end-user.

### [editor.Mergeable](https://godoc.org/github.com/ponzu-cms/ponzu/management/editor#Mergeable)
Mergable enables a CMS end-user to merge the "Pending" content from an outside source into the "Public" section, and thus making it visible via the public content API. It also allows the end-user to reject content. "Approve" and "Reject" buttons will be visible on a the edit page for content submitted.


## API Interfaces

### [api.Createable](https://godoc.org/github.com/ponzu-cms/ponzu/system/api#Createable)
Externalable enables 3rd-party clients (outside the CMS) to send content via a `multipart/form-data` encoded `POST` request to a specific endpoint: `/api/content/create?type=<Type>`. When `api.Createable` is implemented, content will be saved from the request in a "Pending" section which will is visible only within the CMS. 

### [api.Updateable](https://godoc.org/github.com/ponzu-cms/ponzu/system/api#Updateable)
Updateable enables 3rd-party clients (outside the CMS) to update existing content via a `multipart/form-data` encoded `POST` request to a specific endpoint: `/api/content/update?type=<Type>&id=<id>`.

### [api.Deleteable](https://godoc.org/github.com/ponzu-cms/ponzu/system/api#Deleteable)
Updateable enables 3rd-party clients (outside the CMS) to delete existing content via a `multipart/form-data` encoded `POST` request to a specific endpoint: `/api/content/delete?type=<Type>&id=<id>`. Request validation should be employed otherwise any client could delete data from your database.

### [api.Trustable](https://godoc.org/github.com/ponzu-cms/ponzu/system/api#Trustable)
Trustable provides a way for submitted content (via `api.Createable`) to bypass the `editor.Mergeable` step in which CMS end-users must manually click the "Approve" button in order for content to be put in the "Public" section and access via the content API endpoints. `api.Trustable` has a single method: `AutoApprove` which will automatically approve content, bypassing the "Pending" section altogether.