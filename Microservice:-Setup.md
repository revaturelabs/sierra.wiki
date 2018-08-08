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

We use Maven to build our Java projects and push to a Docker registry(Docker Hub). In order to achieve this behavior, the pom.xml file must include the dockerfile-maven-plugin(https://github.com/spotify/docker-maven-plugin). 

You can copy and paste the following exectuions to automatically tag your Docker images. 
```xml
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
```
The configuration section specifies the Docker image repository and the jar file used to build this image. 
```xml
                <configuration>
                   <repository>revaturesierra/${project.artifactId}</repository>
			<buildArgs>
			  <JAR_FILE>${project.build.finalName}.jar</JAR_FILE>
			</buildArgs>
		 </configuration>

```
In order to push to a Docker registry, we need to perform the authentication. We could do this by adding an additional section under <configuration>, however this is not secure since this file will most likely reside in an online repo. Instead, we authenticate by running our Maven command with the following options. 

```
mvn deploy -Ddockerfile.username=$USERNAME  -Ddockerfile.password=$PASSWORD
```

Here is the complete plugin definition we used for our projects.

```xml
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




## `buildspec.yml` (CodeBuild)

The Buildspec.yml file is the configuration used by CodeBuild. We decided to make this configuration flexible and leave this to the developer to define since different project might require different configurations and installation steps for them to build.

An important feature of CodeBuild is that we can use Parameter Store to store our sensitive information, in this case we use it to store our Docker credentials. 

```yml
env:
  parameter-store:
    PASSWORD: dockerPassword
    USERNAME: dockerUser
```

We used a Docker base run-time environment to make it easier to run docker commands without installing the software for it; depending on the project source code we install the necessary software to package the artifact, in this case, we install OpenJDK and Maven. During the install phase is important to add necessary software that requires specific download instructions such as ojdbc in this example.

```yaml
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
```
Our post-build phases performs the mvn deploy command witht the necceary options as mentioned at the end of the dockerfile-maven-plugin section. We also create the image definition file that is used as the artifact to pass into the deployment stage of CodePipeline.

```yml
phases: 
...
     post_build:
    commands:
      - echo Build completed on `date`
      - echo Pushing the Docker image...
      - mvn deploy -Dmaven.test.skip=true -Ddockerfile.username=$USERNAME  -Ddockerfile.password=$PASSWORD
      - echo '[{"name":"CaliberTrainingService","imageUri":"revaturesierra/caliber-trainning-service"}]' > image.json

```

The artifacts section of the document indicates what is passed to the next step in the pipeline. For this project, we pass an image definition json file that indicates what Docker image we need to pull from the registry and what container to pull it to.

```yml
artifacts:
  files: image.json
```

For an example of a buildspec.yml file for Docker visit https://docs.aws.amazon.com/codebuild/latest/userguide/sample-docker.html 

Here is the buildspec.yml that we have used.  

```yml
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
