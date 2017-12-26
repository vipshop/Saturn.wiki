## HomeController
`/console/home`
* `/namespaces` `GET`
* `/namespace` `GET` `@RequestParam(name = "namespace", required = true)`

## JobOverviewController
`/console/job-overview`
* `/jobs` `GET` `@RequestParam(name = "namespace", required = true)`
* `/groups` `GET` `@RequestParam(name = "namespace", required = true)`