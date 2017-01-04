[![](https://img.shields.io/badge/godoc-reference-blue.svg?style=flat-square)](https://godoc.org/github.com/ponzu-cms/ponzu/system/item)

All content managed by the CMS and exposed via the API is considered an "item", and thus should embed the `Item` type. There are many benefits to this, such as becoming automatically sortable by time, and being given default methods that are useful inside and out of the CMS. All content types that are created by the `generate` command via Ponzu CLI will embed Item. 

The `item` package has a number of useful interfaces, which make it simple to add functionality to all content types and other types that embed Item. 

## Interfaces

### [Sortable](https://godoc.org/github.com/ponzu-cms/ponzu/system/item#Sortable)
Enables items to be sorted by time, as per the sort.Interface interface. Sortable is implemented by Item by default.


### [Hookable](https://godoc.org/github.com/ponzu-cms/ponzu/system/item#Hookable)
Provides lifecycle hooks into the http handlers which manage Save, Delete, Approve, and Reject routines 
All methods in its set take an *http.Request and return an error:
BeforeApprove, AfterApprove, BeforeReject, AfterReject, BeforeSave, AfterSave, BeforeDelete, AfterDelete
Hookable is implemented by Item by default as no-ops which are expected to be overridden. 

### [Hideable](https://godoc.org/github.com/ponzu-cms/ponzu/system/item#Hideable)
Tells an API handler that data of this type shouldn’t be exposed outside the system. Hideable types cannot be used as references (relations in Content types).
The `Hide` method, the only method in Hideable, takes an *http.Request and returns an error. A special string constant in the `items` package, `AllowHiddenItem` can be returned as the error from Hide to instruct handlers to show hidden content in specific cases.


### [Pushable](https://godoc.org/github.com/ponzu-cms/ponzu/system/item#Pushable)
If supported by the client, a Pushable item can tell a handler which resources it would like to have ‘pushed’ preemptively to the client. This saves follow-on roundtrip requests for other items which are referenced by the Pushable item. 
The `Push` method, the only method in Pushable, must return a `[]string` containing the `json` field tags of the referenced items within an Item. See examples here: https://godoc.org/github.com/ponzu-cms/ponzu/system/item#Pushable


### [Sluggable](https://godoc.org/github.com/ponzu-cms/ponzu/system/item#Sluggable)
Sluggable makes a struct locatable by URL with it's own path. As an Item implementing Sluggable, slugs may overlap. If this is an issue, make your content struct (or one which embeds Item) implement Sluggable and it will override the slug created by Item's `SetSlug` method with your own.
It is not recommended to override `SetSlug`, but rather the `String` method on your content struct, which will have a similar, more predictable effect.
Sluggable is implemented by Item by default.


### [Identifiable](https://godoc.org/github.com/ponzu-cms/ponzu/system/item#Identifiable)
Identifiable enables a struct to have its ID set/get. Typically this is done to set an ID to -1 indicating it is new for DB inserts, since by default a newly initialized struct would have an ID of 0, the int zero-value, and BoltDB's starting key per bucket is 0, thus overwriting the first record.
Most notable, Identifiable’s `String` method is used to set a meaningful display name for an Item. `String` is called by default in the Admin dashboard to show the Items of certain types, and in the default creation of an Item’s slug.
Identifiable is implemented by Item by default.