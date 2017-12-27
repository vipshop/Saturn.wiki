## HomeController
`/console/home`
* `/namespaces` `GET`
* `/namespace` `GET` `@RequestParam(name = "namespace", required = true)`

## JobOverviewController
`/console/job-overview`
* `/jobs` `GET` `@RequestParam(name = "namespace", required = true)`
* `/groups` `GET` `@RequestParam(name = "namespace", required = true)`
* `/dependent-jobs` `GET` `@RequestParam(name = "namespace", required = true)` `@RequestParam(name = "job_name", required = true)`
* `/depended-jobs` `GET` `@RequestParam(name = "namespace", required = true)` `@RequestParam(name = "job_name", required = true)`
* `/enable-job` `GET` `@RequestParam(name = "namespace", required = true)` `@RequestParam(name = "job_name", required = true)`
* `/disable-job` `GET` `@RequestParam(name = "namespace", required = true)` `@RequestParam(name = "job_name", required = true)`
