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

The bolded parameters are required.
Leave AutoscalingAvailZone, CustomPrivateSubnet, CustomPublicSubnet, and CustomVPC blank if you want a VPC created for you
```AutoscalingAvailZone```<br/> - Availability Zone of the Private Subnet <br/>
```CustomPrivateSubnet```<br/> - Subnet to place Tomcat Servers in (doesn't have to be private just recommended) <br/>
```CustomPublicSubnet```<br/> - Public Subnet for the ELB <br/>
```CustomVPC```<br/> - Name of your VPC that has the above subnets <br/>
```Environment```**<br/> - Choose Prod environment, dev was for testing and doesn't work with CloudWatch template <br/>
```ExistingDBInstanceName```<br/> - DB identifier of you database <br/>
```FileName```<br/> - Name of a file that contains Environment Variables that is stored in the S3 bucket <br/>
```JDKVersion```**<br/> - Name of the jdk you provide in the S3 Resource Bucket <br/>
```KeyPair```**<br/> - Key needed to ssh into EC2s, if you have a custom VPC with a Bastion then provide the key for the bastion and it will be used for the Tomcat Server and Jenkins Server as well <br/>
```ResourceBucket```**<br/> - Name of the S3 bucket containing templates, JDK, Project2Auto.xml, and optionally variables file <br/>
```SSHLocation```<br/> - IP address and cidr to specify range of ip addresses to ssh from, defaults to 0.0.0.0/0, if you want it to be just from your IP address then enter your IP/32 <br/>
```SSMParameter```<br/> - Name of the Parameter setup in Systems Manager Parameter Store <br/>
