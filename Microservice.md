# Microservice Architecture
A Microservice Architecture is a service oriented Architecture comprised of many small services. Services are lightweight to utilize the advantages Microservices creates. Microservice Architectures isolate the services so if any services were to go down all other services will be unaffected and ensure no bottleneck situations. Microservice Architectures Configuration Service holds all the configurations that all services must have while the specific services will have configurations for their specific needs. Services are dependent on this Configuration Service. 

The Microservices Architecture uses a Python Script that creates a Master Template which creates all the services we need. Microservices utilizes ECS to create containers to Deploy. ECS has Clusters which holds the EC2 Container Instances. Within these instances, which is also the Host, we have the services. These services hold the Task for the services and finally within the Task we have the containers. The ELB is connected to all the containers that's within the task.   

The Command to run the script to build.

Example:
```
 .\sierra.exe -f config.json -o template.yml
```
After the architecture is build all you have to do is push a change and it will continuously integrate. 

![](https://raw.githubusercontent.com/revaturelabs/sierra/development/docs/MicroServices2.png)
