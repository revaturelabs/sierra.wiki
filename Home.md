## What is Sierra?

Sierra is a CloudFormation based project to deploy Java applications and supports both Monolithic and Microservice architectures. A single master template calls other templates which configure the individual resources of the overall architecture. Deployment options can be configured using the template's parameters on stack creation.

## Microservice
[Architecture](https://github.com/revaturelabs/sierra/wiki/Microservice)

[Set up](https://github.com/revaturelabs/sierra/wiki/Microservice%3A-Setup)

[User Guide](https://github.com/revaturelabs/sierra/wiki/Microservice%3A-Usage)

[Services](https://github.com/revaturelabs/sierra/wiki/Microservice%3A-Services)

[Pricing](https://github.com/revaturelabs/sierra/wiki/Microservice%3A-Pricing)

## Monolith 
[Architecture](https://github.com/revaturelabs/sierra/wiki/Monolith)

[User Guide](https://github.com/revaturelabs/sierra/wiki/Monolith%3A-Usage)

[Services](https://github.com/revaturelabs/sierra/wiki/Monolith%3A-Services)

[Pricing](https://github.com/revaturelabs/sierra/wiki/Monolith%3A-Pricing)

## Changelog v2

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


