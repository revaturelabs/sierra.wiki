# Setup and Requirements
For our microservice solution to work, it is necessary to add a Dockerfile, the plugin dockerfile-maven-plugin and a builspec.yml file for the configuration of our CI/CD pipeline. 

## Dockerfile and `dockerfile-maven-plugin` 
It is necessary to edit a Dockerfile to specify our Docker image configuration; we include a base image,the artifact created, and an entry point (command to run our microservice). Below is an example of a Dockerfile for our Java application. Dockerfile documentation can be found at https://docs.docker.com/engine/reference/builder
```
FROM openjdk:8-jre
  
ENTRYPOINT ["/usr/bin/java", "-jar", "/service.jar"]

ARG JAR_FILE
ADD target/${JAR_FILE} /service.jar
```

We use Maven to build our Java projects push to a Docker registry(Docker Hub). In order to achieve this behavior, the pom.xml file must include the dockerfile-maven-plugin(https://github.com/spotify/docker-maven-plugin), as the example indicates below.

``` 
     <plugins>
          ...   
          <plugin>
		<groupId>com.spotify</groupId>
		<artifactId>dockerfile-maven-plugin</artifactId>
		<version>1.4.3</version>
		<executions>
		  <execution>
		    <id>default</id>
		    <goals>
		      <goal>build</goal>
		    </goals>
		  </execution>
		  <execution>
		    <id>tag-latest</id>
		    <goals>
		      <goal>tag</goal>
		      <goal>push</goal>
		    </goals>
		    <configuration>
		      <tag>latest</tag>
		    </configuration>
		  </execution>
		  <execution>
		    <id>tag-version</id>
			<goals>
			  <goal>tag</goal>
			  <goal>push</goal>
			</goals>
			<configuration>
			  <tag>${project.version}</tag>
			</configuration>
		  </execution>
		 </executions>
		 <configuration>
                   <repository>revaturesierra/${project.artifactId}</repository>
			<buildArgs>
			  <JAR_FILE>${project.build.finalName}.jar</JAR_FILE>
			</buildArgs>
		 </configuration>
	</plugin>
        ...			
    </plugins>
```
In order to push to a Docker registry, we need to perform the authentication by running our Maven command with the following options. (buildspec.yml specification and example is provided in the following section)

```
mvn deploy -Ddockerfile.username=$USERNAME  -Ddockerfile.password=$PASSWORD
```



## `buildspec.yml` (CodeBuild)


```
version: 0.2
  
env:
  parameter-store:
    PASSWORD: dockerPassword
    USERNAME: dockerUser
phases:
  install:
    commands:
      - apt-get update -y
      - apt-get install -y software-properties-common
      - add-apt-repository ppa:openjdk-r/ppa
      - apt-get update -y
      - apt-get install -y openjdk-8-jdk
      - apt-get install -y maven
      - echo downloading ojdbc6 ...
      - aws s3 cp s3://sierra-bucket/ojdbc6.jar .
      - echo installing ojdbc6 ...
      - mvn install:install-file -Dfile=ojdbc6.jar -DgroupId=com.oracle -DartifactId=ojdbc6 -Dversion=11.2.0 -Dpackaging=jar
  post_build:
    commands:
      - echo Build completed on `date`
      - echo Pushing the Docker image...
      - mvn deploy -Dmaven.test.skip=true -Ddockerfile.username=$USERNAME  -Ddockerfile.password=$PASSWORD
      - echo '[{"name":"CaliberTrainingService","imageUri":"revaturesierra/caliber-trainning-service"}]' > image.json
artifacts:
  files: image.json
```
