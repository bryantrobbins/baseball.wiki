(Updated Jan 2017 to simplify for Alpha release)

There are three high-level components:
* UI - Javascript/HTML/CSS static website that the user uses to construct jobs, submit "jobs" and see job results.
* API - functions used by the API and served through the AWS API Gateway. Can be implemented in AWS Lambda functions.
* Worker - an always-on backend component which processes jobs from a queue and saves their artifacts

Limitations of alpha release:
* Only single output format "Leaderboard" supported, with 100 max rows of output
* Only single data set allowed per job (no joins supported)
* Only 1 custom column per job
* All job artifacts are public, and expire after 30 minutes

API calls:
* SubmitJob - create a "Job" entry in a DyanamoDB database which describes a user's request, and place a notification on a queue that the job should be processed
* GetJobInfo - return job info in a JSON format
* GetDatasets - get a JSON object describing the datasets available to the user

Worker flow (polling in a loop):
* Retrieve job ID from queue
* Retrieve job details from DB
* Call R to execute job steps based on job details
* Upload job artifacts
* Update DB to mark job complete

Available job steps:
* Select data source
* Aggregate data source rows (by column)
* Filter data source rows
* Define new column
* Configure leaderboard (output column, sort direction)