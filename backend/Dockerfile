# 운영 배포용 백엔드 이미지 (deploy/docker-compose.yml 에서 빌드). Oracle Cloud ARM(aarch64)·x86 모두 동작.
FROM eclipse-temurin:17-jdk AS build
WORKDIR /app
COPY gradlew settings.gradle build.gradle ./
COPY gradle gradle
# Windows 에서 받은 저장소는 gradlew 줄 끝이 CRLF 일 수 있어 LF 로 고친다 (안 그러면 exit 127)
RUN sed -i 's/\r$//' gradlew && chmod +x gradlew && ./gradlew --no-daemon dependencies > /dev/null
COPY src src
# 테스트는 CI(GitHub Actions)에서 돌리므로 이미지 빌드에서는 건너뛴다
RUN ./gradlew --no-daemon bootJar -x test \
    && cp "$(ls build/libs/*.jar | grep -v plain)" /app/app.jar

FROM eclipse-temurin:17-jre
ENV TZ=Asia/Seoul \
    JAVA_OPTS="-Xms256m -Xmx1g"
WORKDIR /app
RUN useradd --system --uid 1001 app && mkdir -p /data/uploads && chown -R app /data
COPY --from=build /app/app.jar app.jar
USER app
EXPOSE 8080
ENTRYPOINT ["sh", "-c", "exec java $JAVA_OPTS -jar /app/app.jar"]
