Get help and support on [Slack](https://gophers.slack.com/messages/C3TBV356D)

[![#ponzu on Slack](https://img.shields.io/badge/slack-%23ponzu-blue.svg?colorB=aa00dd)](https://gophers.slack.com/messages/C3TBV356D)
##

[![](https://img.shields.io/badge/godoc-reference-blue.svg?style=flat-square)](https://godoc.org/github.com/ponzu-cms/ponzu/system/addon)

In Ponzu, an "addon" is much like a "plugin" in other CMS / frameworks. The reason for having addons is so that developers who are using Ponzu can have a reliable place to put code that extends the functionality of Ponzu. Since Ponzu has it's own build step, it is important to have a specific directory for addon code, so it gets vendored into the project just like other dependencies. 

Place all "addon" code into the `/addons` directory within the root directory of your Ponzu project. The addons should follow the directory structure of code inside the vendor directory, in the same format you import a package. For example, see the `reference` package (`/addons/github.com/bosssauce/reference`). 

**Note:** ALL addon code must be placed in the `/addons` directory, since a step in building your Ponzu project (during `$ ponzu build`) copies and merges the contents of this folder into the internal `vendor` directory at the path level where your program is built. 

### Addons API

Ponzu's `addon` [package](https://godoc.org/github.com/ponzu-cms/ponzu/system/addon) provides an API to get content from the system as a third-party component. This way you avoid illegal import cycles and other issues you may face when trying to use internal Ponzu packages such as `db` or `item`.

### Official Addons
See the repository of addons created by Ponzu contributors or submitted by the community here: https://github.com/ponzu-cms/addons
 