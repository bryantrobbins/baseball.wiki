ECS is the Amazon EC2 Container Service. Its a Docker management service.

The idea is that a cluster of standard EC2 machines can join an "ECS Cluster," and the cluster can push Docker containers which are distributed across its member instances.

I have a CloudFormation script which currently creates three things:
* An EC2 Container Repository, which holds images of Docker containers I want to run
* An ECS Cluster object (which creates an empty cluster with no instances)
* An Autoscaling Group of EC2 instances

My current problem is that the instance created by the autoscaling group is not able to join the ECS Cluster. I see all items (the repository, cluster, and instance) created successfully in the AWS console.

FOUND AN IAM DIFFERENCE BETWEEN EXAMPLE TEMPLATES AND MY CLOUDFORMATION TEMPLATE. Fixing this now ...


Packer does support pushing Docker images to ECR:
https://www.packer.io/docs/builders/docker.html
