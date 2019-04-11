## Launching the CloudFormation template

In order to use the templates, you will need permissions to use CloudFormation on an AWS account.

1. [Go to CloudFormation in the AWS Management Console.](https://console.aws.amazon.com/cloudformation/home#/stacks)
2. Select "Create Stack".
3. Under "Choose a template", select "Upload a template to Amazon S3" and upload ```TestRoot.yml```. Click next.
4. Fill in the template parameters as needed. See [template parameters](#Template-parameters) for more details on each parameter. Click next.
5. Click next.
6. Select the checkbox acknowledging the creation of IAM roles, and then click next.

Assuming your parameters are valid, the stack should now be launching.

## Template Parameters

The bolded Parameters are required.

```AutoscalingAvailZone```<br/> 
```CustomPrivateSubnet```<br/>
```CustomPublicSubnet```<br/>
```CustomVPC```<br/>
```Environment```**<br/>
```ExistingDBInstanceName```<br/>
```FileName```<br/>
```JDKVersion```**<br/>
```KeyPair```**<br/>
```ResourceBucket```**<br/>
```SSHLocation```<br/>
```SSMParameter```<br/>
