Logical Components:

[[https://github.com/bryantrobbins/baseball/blob/master/docs/img/Architecture-Logical.png]]

In terms of logical components, the website will have:
* A UI component, for defining and submitting analysis.
* An API component, for receiving the UI's submissions.
* An Isolated Worker component, which knows how to do the work of a single submission and return files and metadata upon completion.
* A Metadata Storage component, for keeping track of submitted jobs and their status.
* A File Storage component, for serving files back to the user.

Physical (Implemented) Components:

[[https://github.com/bryantrobbins/baseball/blob/master/docs/img/Architecture-Physical.png]]

In terms of physical components corresponding to the logical components above:
* The Website will be hosted on Amazon Web Services, and take advantage of the services offered there.
* The UI, API, and Worker components will be served as EC2 Container Service (ECS) containers.
* An AWS S3 bucket will be used for File Storage.
* An AWS DynamoDB table will be used for Metadata Storage.