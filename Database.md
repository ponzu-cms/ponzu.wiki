[![](https://img.shields.io/badge/godoc-reference-blue.svg?style=flat-square)](https://godoc.org/github.com/ponzu-cms/ponzu/system/db)

Ponzu includes [BoltDB](https://github.com/boltdb/bolt), an embedded key/value database for Go. With Bolt, there is no need to run a separate database server - which has major benefits. For most content-based sites and apps, there is rarely a need to have a full SQL database server alongside your HTTP server. Ponzu is able to deliver extremely quick and simple setup and deployment, with nearly all the features of a more traditional SQL database-backed system like Wordpress or other CMS.

For more information about BoltDB, visit: https://github.com/boltdb/bolt

From BoltDB’s README:
> Bolt is stable, the API is fixed, and the file format is fixed. Full unit test coverage and randomized black box testing are used to ensure database consistency and thread safety. Bolt is currently used in high-load production environments serving databases as large as 1TB. Many companies such as Shopify and Heroku use Bolt-backed services every day.


### Databases
Ponzu uses two, independent data files: `system.db` and `analytics.db`, both located in the root directory of a Ponzu project. Make sure these files are copied and transferred between hosts when moving or deploying Ponzu.


### Caveats

There are a few things to consider when using an embedded database as opposed to a database server. The most notable is that although it has incredibly impressive performance and can handle enormous read load, super write-heavy systems may want to reconsider Ponzu. That said, there are few instances where content-based sites and apps should exceed the capabilities of Ponzu and BoltDB.

Also, the first process to access a BoltDB data file will have a file lock on it, which means it cannot be simultaneously accessed by multiple processes.
