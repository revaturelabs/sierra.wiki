# Setup and Requirements
For our microservice solution to work, it is necessary to add a Dockerfile, the plugin dockerfile-maven-plugin and a builspec.yml file for the configuration of our CI/CD pipeline. 

## Dockerfile and `dockerfile-maven-plugin` (https://github.com/spotify/docker-maven-plugin)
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



## `buildspec.yml` (CodeBuild)
