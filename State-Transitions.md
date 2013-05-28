Both Scans and Sessions have a state variable. These are the transitions they go through:

Scans
-----

Normal:

* CREATED by the API
* QUEUED by the API
* STARTED by the state_worker.start_scan
* FINISHED by session_finish or scan_start (edge case for empty plan?)

Stopped:

* CREATED by the API
* QUEUED by the API
* STARTED by the state_worker.start_scan
* STOPPING by the API
* STOPPED by the state_worker

Aborted:

* CREATED by the API
* QUEUED by the API
* STARTED by the state_worker.start_scan
* ABORTED by the plugin_worker.run_plugin when a plugin returns a Fatal issue
