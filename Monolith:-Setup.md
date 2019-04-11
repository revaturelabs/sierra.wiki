# Setup and Requirements
In order for Sierra's CloudFormation templates to successfully build, necessary files must be stored and configured in S3 bucket. Additional steps such as environmental variables and dependencies should be configured to ensure your application builds properly through our templates. 

## S3 Bucket Setup

1. Go to S3 and click "Create Bucket"
2. Under "Public Access Settings" make sure you uncheck these policies:
![Policies](https://user-images.githubusercontent.com/47306319/55909080-17e51300-5ba9-11e9-9110-015afe57e944.png)
3. Download these files from the Sierra repository:<br/>
```testJenkins.yml```<br/>
```network.yml```<br/>
```testCloudwatch.yml```<br/>
```testRoot.yml```<br/>
```Project2Auto.xml```<br/><br/>You will also need the JDK rpm file that is needed for your java application.<br/><br/>Before uploading these files to the S3 Bucket, make sure to check that the ```Project2Auto.xml``` is properly configured for your application (check the ```Project2Auto.xml``` section for more information)

## `Project2Auto.xml` (Maven)
In the ```Project2Auto.xml```file you will need to change the GitHub URL to the repository you wish to use.<br/><br/>
For the OJDBC you will need to modify the block referencing it to work with the OJDBC version you are using.<br/><br/>If you are not using OJDBC delete the block.
![xml edits](https://user-images.githubusercontent.com/47306319/55909268-8924c600-5ba9-11e9-80ac-f38db1ba6339.png)

## SSM Parameter Store (Optional)

## Github (Optional)

## RDS (Optional)
