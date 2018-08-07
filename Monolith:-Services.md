# Overview of the AWS Services used

**CodePipeline**: AWS CodePipeline is a continuous integration and continuous delivery service for fast and reliable application and infrastructure updates.
* We opted for CodePipeline because it works seamlessly with CodeBuild and CodeDeploy to ensure continuous delivery and deployment. 
* 

**CodeBuild**: AWS CodeBuild is a fully managed build service that compiles source code, runs tests, and produces software packages that are ready to deploy.
* CodeBuild easily integrates CodePipeline for builds even though the option to automate the process with Jenkins is available and has to be configured manually.



