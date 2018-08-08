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

* `VpcCidr`: Specify the CIDR to use for the VPC that will be created. The default value is `192.172.0.0/16`.
* `SubnetCidr1`: Specify the CIDR to use for one of the subnets that will be created. It cannot be the same value as `SubnetCidr2`. The default value is `192.172.1.0/24`.
* `SubnetCidr2`: Specify the CIDR to use for one of the subnets that will be created. It cannot be the same value as `SubnetCidr1`. The default value is `192.172.2.0/24`.

### ECS Configuration

* `Cluster Size`: Specify how many ECS hosts the cluster will consist of.
* `Instance Type`: Specify the EC2 Instance Type to use for ECS hosts. The type you should use will depend on the requirements of your services.
* `KeyName`: Specifies the EC2 Keypair Name created for the EC2 instances to SSH into.
* `ImageId`: An SSM parameter. We recommend not changing this from the default value.

\* Note that there must be sufficient vCPU and memory between all ECS hosts in the cluster to run your services. If there is not enough resources, the stack will successfully create, but the services will fail to launch properly.

### Environment Variables

If there are environment variables containing sensitive data, you can have them added as template parameters that you specify the values for at stack creation time. See [environment variables](https://github.com/revaturelabs/sierra/wiki/Microservice:-Sierrafile-reference#environment) in the Sierrafile reference for more information.

### Other parameters

* `Github Token`: Used to add webhooks for your GitHub repositories. 