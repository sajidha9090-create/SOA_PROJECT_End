FROM eclipse-temurin:21-jre

WORKDIR /app

COPY target/Eureka-server-0.0.1-SNAPSHOT.war app.war

EXPOSE 9000

ENTRYPOINT ["java", "-jar", "app.war"]