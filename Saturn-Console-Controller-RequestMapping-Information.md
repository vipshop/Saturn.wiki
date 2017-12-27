**该页面正在更新中，用户请忽略**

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
/depending-jobs | GET | **`namespace`** <br> **`jobName`**
/depending-jobs-batch | GET | **`namespace`** <br> **`jobNames`**(英文逗号分隔)
/depended-jobs | GET | **`namespace`** <br> **`jobName`**
/depended-jobs-batch | GET | **`namespace`** <br> **`jobNames`**(英文逗号分隔)
/enable-job | POST | **`namespace`** <br> **`jobName`**
/enable-job-batch | POST | **`namespace`** <br> **`jobNames`**(英文逗号分隔)
/disable-job | POST | **`namespace`** <br> **`jobName`**
/disable-job-batch | POST | **`namespace`** <br> **`jobNames`**(英文逗号分隔)