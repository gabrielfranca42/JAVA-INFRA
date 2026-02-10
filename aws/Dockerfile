FROM  eclipse-temurin:21-jre
WORKDIR aws
COPY target/aws-0.0.1-SNAPSHOT.jar aws.jar
EXPOSE 8080
ENTRYPOINT ["java", "jar", "app.jar"]
