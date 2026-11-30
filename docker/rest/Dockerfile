# JDK alpine base for QuickGO annotation-rest service, geneproduct-rest,ontology-rest service and quickgo-client service
FROM eclipse-temurin:21-jre-alpine


# quickgo user/group for security
RUN addgroup -S quickgo && adduser -S quickgo -G quickgo
USER quickgo:quickgo

ARG JAR_FILE=app.jar
COPY ${JAR_FILE} /app/app.jar


# Spring Boot default port
ENV PORT=8080
EXPOSE 8080 9090

ENTRYPOINT ["java","-jar","/app/app.jar"]