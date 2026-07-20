#Build Stage

FROM maven:3.8.6-openjdk-11 As build

WORKDIR /build

COPY pom.xml .

COPY src ./src

RUN mvn clean package -DskipTests

#Second stage

FROM eclipse-temurin:11-jre-jammy
WORKDIR /app

COPY --from=build /build/target/spring-boot-web.jar /app/app.jar

RUN addgroup --system appgroup && adduser --system --ingroup appgroup appuser

RUN chown -R appuser:appgroup /app

USER appuser

EXPOSE 8080

CMD ["java", "-jar", "app.jar"]

