## v2

•	Added a Root template to modularize project templates and objectives

•	Employed a DevOps Pipeline using Jenkins instead of AWS CodePipeline.

•	Jenkins template configured automatically with Groovy scripts and CLI configurate.

•	CloudWatch formation templates sets up monitoring on EC2 instances with a dashboard.

•	Autoscaling and Elastic Load Balance implemented through CloudFormation templates.

•	Added the ability to build other projects such as .NET and Node.js in Pipelines.

•	Webhooks configured to make updates for the project’s CloudFormation in an S3.

•	Included the ability to configure with existing VPC Networks.

•	Provisioned CloudWatch alarms monitoring metrics in EC2s, RDS, and ELB

•	Procured environment variables stored in the SSM parameter store.