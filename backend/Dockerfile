# Stage 1: Build
FROM maven:3.9.9-eclipse-temurin-21 AS build

WORKDIR /app

COPY pom.xml .
COPY src ./src

RUN mvn clean package -DskipTests

# Stage 2: Runtime
FROM eclipse-temurin:21-jre-jammy

WORKDIR /app

COPY --from=build /app/target/*.jar app.jar
RUN java -Djarmode=tools -jar app.jar extract --destination extracted && rm app.jar

WORKDIR /app/extracted

RUN java -XX:ArchiveClassesAtExit=app.jsa \
  -Dspring.context.exit=onRefresh \
  -Dspring.flyway.enabled=false \
  -Dspring.jpa.hibernate.ddl-auto=none \
  -Dspring.jpa.database=POSTGRESQL \
  -Dspring.jpa.properties.hibernate.boot.allow_jdbc_metadata_access=false \
  -Dspring.datasource.hikari.initialization-fail-timeout=-1 \
  -DDB_PASSWORD=dummy \
  -jar app.jar

EXPOSE 8080

ENTRYPOINT ["java", "-XX:SharedArchiveFile=app.jsa", "-XX:TieredStopAtLevel=1", "-jar", "app.jar"]
