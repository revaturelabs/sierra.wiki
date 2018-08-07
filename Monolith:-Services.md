# Overview of the AWS Services used

**CodePipeline**: AWS CodePipeline is a continuous integration and continuous delivery service for fast and reliable application and infrastructure updates.
  * We opted for CodePipeline because it works seamlessly with CodeBuild and CodeDeploy to ensure continuous delivery and deployment. 

**CodeBuild**: AWS CodeBuild is a fully managed build service that compiles source code, runs tests, and produces software packages that are ready to deploy.
  * CodeBuild easily integrates CodePipeline for builds even though the option to automate the process with Jenkins is available and has to be configured manually.

**CodeDeploy**: AWS CodeDeploy is a service that automates software deployments. It easier for you to rapidly release new features, helps you avoid downtime during application deployment, and handles the complexity of updating your applications. 
  * CodeDeploy is a part of CodePipeline so automating deployments to production is important. New validated and verified features of an application are easily deployed with Elastic Beanstalk

**Elastic Beanstalk**: 




