### Microservice Architecture
A Microservice Architecture is a service oriented Architecture comprised of many small services. Services are lightweight to utilize the advantages Microservices creates. Microservice Architectures isolate the services so if any services were to go down all other services will be unaffected and ensure no bottleneck situations. Microservice Architectures Configuration Service holds all the configurations that all services must have while the specific services will have configurations for their specific needs. Services are dependent on this Configuration Service. 

The Microservices Architecture uses a Python Script that creates a Master Template which creates all the services we need. The Command to run the script to build.

```
 /.Sierra -f config.json -o template.yml
```
 
### Parameters of the Master Template

   
**Cluster Size**
Specifies how many clusters the template should implement.

**Environment Variables**
The user is able to specify and implement their own Environment Variables into the template.

**Github Token**

**Instance Type**
Specifies the EC2 Instance Type the Template will create. The EC2 Instances vary in propose power, and prices. 

**KeyName**
Specifies the EC2 Keypair Name created for the EC2 instances to SSH into.
    Type: AWS::EC2::KeyPair::KeyName

**SubnetCidr**
Creates a VPC Subnet for the Master Template. Can use the Default Subnet.
    Default: 192.172.1.0/24

**VpcCidr**
Creates a VPC for the Master Template. Can use the Default VPC.
    Default: 192.172.0.0/16
