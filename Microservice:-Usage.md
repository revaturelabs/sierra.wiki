# Usage

## Running Sierra for Microservices

To run Sierra for Microservices, you should first create a Sierrafile that describes how your services should be configured. Then [download the latest release of Sierra for Microservices](https://github.com/revaturelabs/sierra/releases). You can then run the program executable directly by passing your Sierrafile to it, no extra setup required.

```bash
# For Windows
$ .\sierra.exe --file Sierrafile --out template.yml

# For Linux
$ ./sierra --file Sierrafile --out template.yml
```
If you do not trust pre-compiled executable files, you can run the code directly if you have Python installed.

```bash
# Clone the repo (or download the zip)
$ git clone https://github.com/revaturelabs/sierra.git

# Move into the Sierra for Microservices folder
$ cd sierra/microservices

# Install pipenv
$ pip install pipenv

# Setup the Python virtual environment
$ pipenv install

# Run the code
$ pipenv run python -m sierra --file Sierrafile --out template.yml
```

## Launching the CloudFormation template

In order to use the generated template, you will need permissions to use CloudFormation on an AWS account.

1. [Go to CloudFormation in the AWS Management Console.](https://console.aws.amazon.com/cloudformation/home#/stacks)
2. Select "Create Stack".
3. Under "Choose a template", select "Upload a template to Amazon S3" and upload your file. Click next.
4. Fill in the template parameters as needed. See [template parameters](#template-parameters) for more details on each parameter. Click next.
5. Click next.
6. Select the checkbox acknowledging the creation of IAM roles, and then click next.

Assuming your parameters are valid, the stack should now be launching.

## Template parameters

### Network Configuration

* `VpcCidr`: Creates a VPC for the Master Template. Can use the Default VPC. Default is `192.172.0.0/16`.
* `SubnetCidr1`: Creates a VPC Subnet for the Master Template. Can use the Default Subnet. Default is `192.172.1.0/24`.
* `SubnetCidr2`: Creates a VPC Subnet for the Master Template. Can use the Default Subnet. Default is `192.172.2.0/24`.

### ECS Configuration

* `Cluster Size`: Specifies how many clusters the template should implement.
* `Instance Type`: Specifies the EC2 Instance Type the Template will create. The EC2 Instances vary in propose power, and prices. 
* `KeyName`: Specifies the EC2 Keypair Name created for the EC2 instances to SSH into.
* `ImageId`: An SSM parameter. We recommend not changing this from the default value.

### Environment Variables

The user is able to specify and implement their own Environment Variables into the template.

### Other parameters

* `Github Token`: Used to add webhooks for your GitHub repositories. 