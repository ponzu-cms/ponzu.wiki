## Quickstart

1. Requires Go 1.8+
2. `$ go get github.com/ponzu-cms/ponzu/…`
3. `$ ponzu new github.com/nilslice/reviews`
4. `$ cd $GOPATH/src/github.com/nilslice/reviews`
5. `$ ponzu generate review title:”string” author:”string” rating:”float64” body:”string” website_url:”string” items:”[]string” photos:”[]string”`
6. `$ ponzu build`
7. `$ ponzu run`
8. Open browser to http://localhost:8080/admin
  - One-time initialization to set configuration
  - All fields can be changed in Configuration afterward

