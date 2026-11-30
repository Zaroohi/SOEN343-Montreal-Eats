# Production image for the demo platform: build the Spring Boot jar, then run it on a JRE.
# Local development with hot reload uses Dockerfile.dev (see docker-compose.yml).
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app
COPY pom.xml .
RUN mvn -B -q dependency:go-offline
COPY src src
# Tests run on the developer's machine (./mvnw test); skip them here to keep the image build fast.
RUN mvn -B -DskipTests package

FROM eclipse-temurin:21-jre
WORKDIR /app
COPY --from=build /app/target/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/app.jar"]
