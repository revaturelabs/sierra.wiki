# Overview of Services Used for Microservices

![A diagram of sample infrastructure created by Sierra for Microservices](https://raw.githubusercontent.com/revaturelabs/sierra/development/docs/MicroServices2.png)

## CloudFormation

AWS CloudFormation provides a common language for you to describe and provision all the infrastructure resources in your cloud environment.

* CloudFormation can provision infrastructure as code. We created templates that specify the resources and parameters we needed all on one file. If done correctly CloudFormation will attempt to build the infrastructure specified in the template created. 

## CodePipeline

AWS CodePipeline is a continuous integration and continuous delivery service for fast and reliable application and infrastructure updates. 

* We chose to use Codepipeline because it integrates well into other AWS services seamlessly. CodePipeline enables us to quickly and effectively update our infrastructure automatically.  

## CodeBuild

AWS CodeBuild is a fully managed build service that compiles source code, runs tests, and produces software packages that are ready to deploy.

* CodeBuild naturally integrates well with CodePipeline. CodeBuild is continuously scalable and will adjust to the workload so there are never any builds in queue, which means frequent builds won’t slow down CodeBuild.

## Elastic Container Service (ECS)

Amazon ECS is a highly scalable, high-performance container orchestration service that supports Docker containers and allows you to easily run and scale containerized applications on AWS.

* ECS is used to deploy the services in a flexible and modular way utilizing containers. The advantages for using ECS with a microservice architecture is Modularization and Isolation. Isolated services makes it less likely to have a single point of failure and other services will not have an impact on the other services. Like other AWS services it highly scalable, testable, and resilient.  

## Elastic Compute Cloud (EC2)

Amazon EC2 provides scalable computing capacity in the AWS cloud.

* ECS uses EC2 instances to run container hosts (the instances themselves are referred to as container instances). Within the container instances you have the Services that specify the Task and containers. The ELB was used directly on the containers and use that DNS for the users to utilize. 

## Virtual Private Cloud (VPC)

Amazon VPC lets you provision a logically isolated section of the AWS Cloud where you can launch AWS resources in a virtual network that you define.

* Utilizing VPC is a standard practice because the VPC adds extra security to the infrastructure. It wouldn’t be wise to let all of your instances open to the public, so we used the VPC to isolate a section of the cloud just for our infrastructure and have a secure entry point into the VPC. VPCs are very cost effective way to highly secure your infrastructure. 

## Identity and Access Management (IAM)

IAM enables you to securely control access to AWS services and resources for your users. Using IAM, you can create and manage AWS users and groups and use permissions to allow and deny their permissions to AWS resources.

* Identity and Access Management (IAM) was utilized to assign roles to certain services so they would have permission to access each other. 

## Simple Storage Service (S3)

Amazon S3 has a simple web services interface that you can use to store and retrieve any amount of data, at any time, from anywhere on the web.

* The CloudFormation Templates that were created would be stored in S3 and would constantly update the templates whenever the project was pushed or updated.

## Relational Database Service (RDS)

> While not explicitly part of the generated template, it is possible to use RDS with Sierra for Microservices

Amazon RDS is a web service that makes it easier to set up, operate, and scale a relational database in the cloud.