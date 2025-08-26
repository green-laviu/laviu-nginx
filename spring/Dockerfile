FROM openjdk:21-jdk-slim

WORKDIR /app

COPY ./*.jar ./application.jar

RUN chmod +x ./application.jar

EXPOSE 8080

ENTRYPOINT ["java", "-jar", "-Dspring.profiles.active=dev", "application.jar"]