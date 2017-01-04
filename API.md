[![](https://img.shields.io/badge/godoc-reference-blue.svg?style=flat-square)](https://godoc.org/github.com/ponzu-cms/ponzu/system/api)

### Endpoints
#### Get Contents by Type (multiple items)
 - `/api/contents&type=<Type>`
 - optional params:
  - order (string: ASC / DESC, default: DESC)
  - count (int: -1 - N, default: 10, -1 returns all)
  - offset (int: 0 - N, default: 0)
 - Must be a `GET` request

#### Get Content by Type (single item)
 - `/api/content&type=<Type>&id=<ID>`
 - Must be a `GET` request

#### Get Content by Slug (single item)
 - `/api/content&slug=<Slug>`
 - Must be a `GET` request

#### New Content (single item)
 - `/api/content/external&type=<Type>`
 - Type must implement `api.Externalable` interface
 - Must be a `POST` request

All API endpoints are CORS-enabled and API requests are recorded by your system to generate graphs of total requests and unique client requests within the Admin dashboard.
