# Setup and Requirements
In order for Sierra's CloudFormation templates to successfully build, necessary files must be stored and configured in S3 bucket. Additional steps such as environmental variables and dependencies should be configured to ensure your application builds properly through our templates. 

## S3 Bucket Setup

1. Go to S3 and click "Create Bucket"
2. Uncheck under Public access settings make sure you uncheck these policies:

3. Download these files from the repository:<br/>
```testJenkins.yml```<br/>
```network.yml```<br/>
```testCloudwatch.yml```<br/>
```testRoot.yml```<br/>
```Project2Auto.xml```<br/><br/>You will also need the JDK that is needed for the application.<br/><br/>Upload these files to the S3 Bucket.

## `Project2Auto.xml` (Maven)

## SSM Parameter Store (Optional)

## Github (Optional)

## RDS (Optional)
