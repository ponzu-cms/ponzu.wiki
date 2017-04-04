[![](https://img.shields.io/badge/godoc-reference-blue.svg?style=flat-square)](https://godoc.org/github.com/ponzu-cms/ponzu/cmd/ponzu)

The Ponzu CLI is installed as ‘ponzu’ on your system after running:
```bash
$ go get github.com/ponzu-cms/ponzu/…
```
Use the CLI to create and manage Ponzu projects, similar to the Rails CLI.

## Commands
### new
  - creates a new project in your $GOPATH, named by the argument after new.
  - `$ ponzu new github.com/nilslice/reviews`

### generate (or g, gen) 
  - generates boilerplate code for various Ponzu components, such as `content`.
  - `$ ponzu gen content review title:"string" author:"string" rating:"float64" body:"string" website_url:"string" item:"[]string" photos:"[]string"`
    - created 'content/review.go'
    - the key:value pairs supplied after the name ‘review’ are converted into the Review struct fields and the type for each field, as well as a `json` tag with an auto-generated name.

**Input View Specifiers** _(optional)_
  - a third, optional parameter to the key:value pairs (such as `body:"string":richtext`) can be added to specify the input view. The available view specifiers, and their generated view functions are:

| CLI parameter | Generates |
|---------------|-----------| 
| checkbox | `editor.Checkbox()` |
| custom | generates a pre-styled empty div to fill with HTML |
| file | `editor.File()` |
| hidden | `editor.Input()` + uses type=hidden |
| input, text | `editor.Input()` |
| richtext | `editor.Richtext()` |
| select | `editor.Select()` |
| textarea | `editor.Textarea()` |
| tags | `editor.Tags()` |

### build
  - runs the build step for Ponzu projects. This copies files into their required locations and compiles your code.
  - `$ ponzu build`
    - this creates a ‘ponzu-server’ binary in the root directory of your project`
  - ‘build’ has an optional flag `--gocmd` that can be used to set a different `go` binary used to compile code. This is helpful when testing different versions of Go.
  - `$ ponzu --gocmd=go1.8beta2 build`

### run
  - starts the Ponzu server on default or specified ports. Run takes arguments to control which services (the API, and / or the Admin interface) are started.
  - `$ ponzu run` 
    - will start the API and Admin interface on port 8080`
  ‘run’ also has flags to configure HTTPS (in production via Let’s Encrypt, and self-signed for development - both of which are automatically handled). Ex:
  - `$ ponzu --devhttps run` 
    - generates certificates and places the files into the right location for the TLS server to use, listening on port 10443.
  - `$ ponzu --https run`
    - communicates with Let’s Encrypt to fetch free SSL certificates that are fully production-ready.
    - It looks at the domain name and email address you needed to add when you initialized the system (after first ‘run’) and uses those configurations for the certificates. A TLS server will also start, listening on port 443.
  - `$ ponzu --port=3333 --https admin`
    - will run the Admin interface ONLY on port 3333 and TLS server for the Admin interface on port 443.
    - To run both API and Admin, leave the argument blank, or pass admin,api with no spaces or in reverse order: api,admin.
