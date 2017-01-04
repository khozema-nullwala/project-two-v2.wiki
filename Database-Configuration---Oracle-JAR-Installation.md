# Installing ojdbc6.jar inside the local maven repository. 

1 - Download the ojdbc6.jar from the given link -  [Oracle JAR](http://www.oracle.com/technetwork/apps-tech/jdbc-112010-090769.html)

2 - Download maven from the given link - [Maven Download](https://maven.apache.org/download.cgi)

3 - Once the maven folder is extracted add the following path to the system `PATH` variable so that we can execute the `mvn` commands from command prompt

	path_to_maven\apache-maven-X.X.X\bin

4 - Copy the ojdbc6.jar to a specific location and then use that location to run the following command on the command prompt.

	mvn install:install-file -Dfile=path_to_ojdbc6/ojdbc6.jar -DgroupId=com.oracle -DartifactId=ojdbc6 -Dversion=11.2.0 -Dpackaging=jar

5 - Once the installation is succeeded use the following dependency.
```XML
	<dependency>
		<groupId>com.oracle</groupId>
		<artifactId>ojdbc6</artifactId>
		<version>11.2.0</version>		
	</dependency>
```	
