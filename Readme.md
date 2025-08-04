# Java App Remote Deployment

This repository demonstrates how to build a Gradle project, generate a `.jar` file, and upload it to a remote server (Linux droplet)

## Features

- Simple Gradle Java project
- `.jar` built using `./gradlew build`

## Upload & Deployment Steps

1. Build the project:

   ```bash
   ./gradlew build

2. Upload the generated .jar file to your remote server:

 scp C:\Users\shahz\IdeaProjects\java-app\build\libs\java-app-1.0-SNAPSHOT.jar root@138.68.80.172:/opt

3. SSH into the remote server:

 ssh root@138.68.80.172

4. Run the JAR:
 
 java -jar /opt/java-app-1.0-SNAPSHOT.jar

 

