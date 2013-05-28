Both Scans and Sessions have a state variable. These are the transitions they go through:

Scans
-----

CREATED: The scan has been created. It has a plan and configuration and it sits in the database until someone queues it.

QUEUED: The scan has been put in the queue, scheduled to be run

STARTED: The scan has been started from the queue. It's sessions are now executing.

FINISHED: The scan and its sessions have successfully executed

STOPPING: The scan is in the process of stopping as a result of a user action to cancel/stop. The scan stays in this state until all (running) sessions have been stopped.
STOPPED: The scan is in the final state of being stopped. Including all it's sessions.

FAILED: The scan has failed because a fatal error occurred in Minion's backend OR because a plugin returned a Fatal error OR because OR because the site ownership verification failed. The session that failed is set to FAILED too and all subsequent CREATED sessions are marked CANCELLED.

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

Failed:

* CREATED by the API
* QUEUED by the API
* STARTED by the state_worker.start_scan
* FAILED by the plugin_worker.run_plugin when a plugin returns a Fatal issue

Sessions
--------

Normal:

* CREATED
* QUEUED
* STARTED
* FINISHED
