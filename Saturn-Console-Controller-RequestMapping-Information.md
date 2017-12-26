## HomeController
`/console/home`
* `/namespace_list` `GET`
* `/namespace_info` `GET` `@RequestParam(name = "namespace", required = true)`

## JobOverviewController
`/console/job_overview`
* `/jobs` `GET` `@RequestParam(name = "namespace", required = true)`
* `/groups` `GET` `@RequestParam(name = "namespace", required = true)`