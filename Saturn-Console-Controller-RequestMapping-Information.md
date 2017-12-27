## HomeController
`/console/home`
* `/namespaces` `GET`
* `/namespace` `GET` `@RequestParam(name = "namespace", required = true)`

## JobOverviewController
`/console/job-overview`
* `/jobs` `GET` `@RequestParam(name = "namespace", required = true)`
* `/groups` `GET` `@RequestParam(name = "namespace", required = true)`
* `/dependent-jobs` `GET` `@RequestParam(name = "namespace", required = true)` `@RequestParam(name = "jobName", required = true)`
* `/depended-jobs` `GET` `@RequestParam(name = "namespace", required = true)` `@RequestParam(name = "jobName", required = true)`
* `/enable-job` `GET` `@RequestParam(name = "namespace", required = true)` `@RequestParam(name = "jobName", required = true)`
* `/disable-job` `GET` `@RequestParam(name = "namespace", required = true)` `@RequestParam(name = "jobName", required = true)`
