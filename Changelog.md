## v2

•	Changed the Root template to modularize Network, Jenkins, Database, and CloudWatch features.

•	Employed a DevOps Pipeline using Jenkins instead of AWS CodePipeline.

•	Jenkins template configured automatically with Groovy scripts and CLI scripts.

•	CloudWatch template sets up monitoring on EC2 instances and RDS with a dashboard and widgets.

•	Added the ability to build other projects such as .NET and Node.js in Pipelines with the use of AMI's (meaning not automated yet).

•	Webhooks path is outputted to make updates for the project in an S3.

•	Included the ability to configure with an existing VPC that has existing private and public subnets.

•	Provisioned CloudWatch alarms monitoring metrics in EC2s, RDS, and ELB

•	Procured environment variables stored in the SSM parameter store.