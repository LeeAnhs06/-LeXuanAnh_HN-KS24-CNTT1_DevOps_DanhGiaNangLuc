FROM gradle:8.7-jdk17 AS build
WORKDIR /src
COPY --chown=gradle:gradle . .
RUN sed -i 's/\r$//' gradlew && chmod +x gradlew
RUN ./gradlew --no-daemon bootJar
RUN jlink --add-modules java.base,java.logging,java.management,java.naming,java.desktop,java.instrument,java.sql,java.scripting,jdk.unsupported,java.net.http,java.security.jgss --output /opt/shoplite-jre

FROM bellsoft/liberica-runtime-container:jre-17-slim-musl
WORKDIR /app
ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}
RUN addgroup -S shop && adduser -S shop -G shop
COPY --from=build --chown=shop:shop /src/build/libs/*.jar /app/shoplite.jar
USER shop
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "/app/shoplite.jar"]