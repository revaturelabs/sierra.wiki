### Microservice Architecture
 
### Parameters of the Master Template
The Master Template of the Microservices Architecture has all the configurations for the sub template it creates.
   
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
