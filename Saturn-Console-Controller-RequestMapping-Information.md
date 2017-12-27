说明：RequestParam参数, 加粗的是必填, 否则是可选
## HomeController
RootPath: `/console/home`

Uri | Method | RequestParam 
----|--------| -----
/namespaces | GET |
/namespace | GET | **`namespace`**

## JobOverviewController
RootPath: `/console/job-overview`

Uri | Method | RequestParam 
----|--------| -----
/jobs | GET | **`namespace`**
/groups | GET | **`namespace`** 
/dependent-jobs | GET | **`namespace`** <br> **`job_name`**
/dependent-jobs-batch | GET | **`namespace`** <br> **`job_names[]`**
/depended-jobs | GET | **`namespace`** <br> **`job_name`**
/depended-jobs-batch | GET | **`namespace`** <br> **`job_names[]`**
/enable-job | GET | **`namespace`** <br> **`job_name`**
/enable-job-batch | GET | **`namespace`** <br> **`job_names[]`**
/disable-job | GET | **`namespace`** <br> **`job_name`**
/disable-job-batch | GET | **`namespace`** <br> **`job_names[]`**