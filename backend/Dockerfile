# ---------- Stage 1: build the jar with Maven ----------
FROM maven:3.9-eclipse-temurin-21 AS build
WORKDIR /app

# Download dependencies first (cached until pom.xml changes)
COPY pom.xml .
RUN mvn -B dependency:go-offline

# Build the app (tests already ran in the Jenkins "Maven Test" stage)
COPY src ./src
RUN mvn -B package -DskipTests

# ---------- Stage 2: small image with only Java + the jar ----------
FROM eclipse-temurin:21-jre-alpine
WORKDIR /app
COPY --from=build /app/target/app.jar app.jar

# Run as a normal user, not root
RUN addgroup -S -g 1001 app && adduser -S -u 1001 -G app app
# numeric, so Kubernetes can verify it is not root
USER 1001

EXPOSE 8080
ENTRYPOINT ["java", "-XX:MaxRAMPercentage=75", "-jar", "app.jar"]