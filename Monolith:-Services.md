# Overview of the AWS Services used

**Elastic Beanstalk**: AWS Elastic Beanstalk is an easy-to-use service for deploying and scaling web applications and services. You can simply upload your code and Elastic Beanstalk automatically handles the deployment, from capacity provisioning, load balancing, auto-scaling to application health monitoring.
  * Implementation and configurations were finished, but deployment was not functioning.

**Elastic Compute Cloud**: is a web service that provides secure, resizable compute capacity in the cloud. It is designed to make web-scale cloud computing easier for developers.
  * The Tomcat server on which the java applications is configured on an EC2 instance. The type of the instance depends on the application that uses it.

**Virtual Private Cloud**:  lets you provision a logically isolated section of the AWS Cloud where you can launch AWS resources in a virtual network that you define.
  * With a VPC, the infrastucture has solid layer of security, by using a NAT access to the internet is controlled accordingly. Within the VPC, there exist public subnet with a bastion firewall and a private subnet with the tomcat server running the applications.

**Simple Storage Service**: is object storage built to store and retrieve any amount of data from anywhere – web sites and mobile apps, corporate applications, and data from devices.
  * S3 stores the templates for the architecture created from CloudFormation. Artifacts created from CodeBuild and any other static or media files are also found in S3

**Relational Database Service**: makes it easy to set up, operate, and scale a relational database in the cloud. It provides cost-efficient and resizable capacity while automating time-consuming administration tasks such as hardware provisioning, database setup, patching and backups. 
  * RDS set ups the databases for the applications and provides weekly backups for all the data. 

**Identity and Access Management**: enables you to manage access to AWS services and resources securely. Using IAM, you can create and manage AWS users and groups, and use permissions to allow and deny their access to AWS resources. 
  * Granted permissions to groups with users that had roles with policies to the account running those applications.

**CloudFormation**: provides a common language for you to describe and provision all the infrastructure resources in your cloud environment. CloudFormation allows you to use a simple text file to model and provision, in an automated and secure manner, all the resources needed for your applications across all regions and accounts. This file serves as the single source of truth for your cloud environment. 
  * Using CloudFormation, provisioned templates for each component necessary for the architecture to work. Templates for network, CloudWatch, EC2 instance, and Jenkins were created to make the infrastructure modular. A master template references all the remaining templates and the Monolithic Architecture is created.

**SSM Parameter Store**: provides secure, hierarchical storage for configuration data management and secrets management. You can store data such as passwords, database strings, and license codes as parameter values. 
  * SSM stores sensitive environment variables that applications need to function. 

**Elastic File System**: a file system that any number of EC2 instances can mount at the same time, and your instances can be in multiple Availability Zones in a region. Any file that is stored in the Elastic File System is visible to all EC2 instances that have the file system mounted.
  * Used to deploy what is built by the Jenkins to the Tomcat server