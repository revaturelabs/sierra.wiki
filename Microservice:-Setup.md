# Setup and Requirements
For our microservice solution to work, it is necessary to add a Dockerfile, the plugin dockerfile-maven-plugin and a builspec.yml file for the configuration of our CI/CD pipeline. 

## Dockerfile and `dockerfile-maven-plugin` (https://github.com/spotify/docker-maven-plugin)
It is necessary to edit a Dockerfile to specify our Docker image configuration; we include a base image,the artifact created, and an entry point (command to run our microservice). Below is an example of a Dockerfile for our Java application. Dockerfile documentation can be found at https://docs.docker.com/engine/reference/builder
```
FROM openjdk:8-jre
  
ENTRYPOINT ["/usr/bin/java", "-jar", "/service.jar"]

ARG JAR_FILE
ADD target/${JAR_FILE} /service.jar
```

We use Maven to build our Java projects push to a Docker registry(Docker Hub). In order to achieve this behavior, the pom.xml file must include the dockerfile-maven-plugin, as the example indicates below.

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
