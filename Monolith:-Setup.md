# Setup and Requirements
In order for Sierra's CloudFormation templates to successfully build, necessary files must be stored and configured in S3 bucket. Additional steps such as environmental variables and dependencies should be configured to ensure your application builds properly through our templates. 

## S3 Bucket Setup (Required)

1. Go to S3 and click "Create Bucket"
2. Under "Public Access Settings" make sure you uncheck these policies:
![Policies](https://user-images.githubusercontent.com/47306319/55909080-17e51300-5ba9-11e9-9110-015afe57e944.png)
3. Download these files from the Sierra repository:<br/>
```testJenkins.yml```<br/>
```network.yml```<br/>
```testCloudwatch.yml```<br/>
```testRoot.yml```<br/>
```Project2Auto.xml```<br/><br/>You will also need the JDK rpm file that is needed for your java application.<br/><br/>Before uploading these files to the S3 Bucket, make sure to check that the ```Project2Auto.xml``` is properly configured for your application (check the ```Project2Auto.xml``` section for more information)
4. Make the Project2Auto.xml and JDK rpm files public
5. Environment Variables File (optional) - If you want to add environment variables to the Tomcat Server you can either add a file here that contains the environment variables, setup a Parameter in Systems Manager Parameter Store (guide below), or do both. Make sure that this is public like Project2Auto.xml and the JDK rpm file. If you want to have a file in the S3 bucket here is an example.
![FileExample](https://user-images.githubusercontent.com/22106796/55969018-179d5400-5c4b-11e9-92dd-0cb086dacbe2.png)

## `Project2Auto.xml` (Required) (Maven)
In the ```Project2Auto.xml```file you will need to change the GitHub URL to the repository you wish to use.<br/><br/>
For the OJDBC you will need to modify the block referencing it to work with the OJDBC version you are using.<br/><br/>If you are not using OJDBC delete the block.
![xml edits](https://user-images.githubusercontent.com/47306319/55909268-8924c600-5ba9-11e9-80ac-f38db1ba6339.png)

## SSM Parameter Store (Optional)
If you want environment variables that are stored securely use this. Recommended for RDS connection, usernames, and passwords.
1. Go to AWS Systems Manager and navigate to the Parameter Store tab.
2. Click create parameter and for type choose StringList
3. Enter the environment variables you need for your project in the format KEY='Value',KEY='Value',...
![Example](https://user-images.githubusercontent.com/22106796/55966140-dce4ed00-5c45-11e9-8432-49bdfb8e9b4d.png)

## Github (Optional)
If you are using an OJDBC jar file for your project make sure that the OJDBC jar is in your Github next to your ```pom.xml```

## RDS (Optional)
If your project has an RDS make sure that you have an environment variable to connect to your database that looks like the variable JDBC-URL in the example above.