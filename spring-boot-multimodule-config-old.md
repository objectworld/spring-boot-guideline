# Spring Boot 멀티모듈 권장 설정 방법

## 🎯 권장 접근법: Spring Profile + Classpath 기반

가장 안전하고 표준적인 방법은 **개발 환경에서만 절대 경로를 사용**하고, **운영 환경에서는 classpath를 사용**하는 것입니다.

## 📁 프로젝트 구조 (Log4j2 포함)
```
parent-project/
├── pom.xml (parent)
└── module-a/
    ├── pom.xml
    └── src/main/resources/
        ├── application.yml
        ├── application-default.yml (개발 환경)
        ├── application-prod.yml (운영 환경)
        ├── data/
        │   └── app-data.xml (공통 설정 정보)
        ├── config/
        │   ├── log4j2-default.xml (개발용)
        │   └── log4j2-prod.xml (운영용)
        └── log4j2.xml (기본 설정, 선택사항)
```

## 🔧 1. Parent POM 설정 (Log4j2 버전 관리)

```xml
<project>
    <groupId>com.example</groupId>
    <artifactId>parent-project</artifactId>
    <version>1.0.0</version>
    <packaging>pom</packaging>
    
    <properties>
        <maven.compiler.source>17</maven.compiler.source>
        <maven.compiler.target>17</maven.compiler.target>
        <project.build.sourceEncoding>UTF-8</project.build.sourceEncoding>
        <spring-boot.version>3.5.4</spring-boot.version>
        <!-- Log4j2 버전 명시적 관리 (보안 업데이트 대응) -->
        <log4j2.version>2.23.1</log4j2.version>
    </properties>
    
    <dependencyManagement>
        <dependencies>
            <dependency>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-dependencies</artifactId>
                <version>${spring-boot.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
            
            <!-- Log4j2 BOM으로 버전 통일 -->
            <dependency>
                <groupId>org.apache.logging.log4j</groupId>
                <artifactId>log4j-bom</artifactId>
                <version>${log4j2.version}</version>
                <type>pom</type>
                <scope>import</scope>
            </dependency>
        </dependencies>
    </dependencyManagement>
    
    <!-- Maven profiles 없음 - Spring Boot Profile만 사용 -->
</project>
```

## ⚙️ 2. Child 모듈 POM 설정

```xml
<project>
    <parent>
        <groupId>com.example</groupId>
        <artifactId>parent-project</artifactId>
        <version>1.0.0</version>
    </parent>
    
    <artifactId>module-a</artifactId>
    
    <dependencies>
        <!-- Spring Boot Starter Web (기본 Logback 제외) -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-web</artifactId>
            <exclusions>
                <exclusion>
                    <groupId>org.springframework.boot</groupId>
                    <artifactId>spring-boot-starter-logging</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
        
        <!-- Log4j2 Starter 추가 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-log4j2</artifactId>
        </dependency>
        
        <!-- 비동기 로깅을 위한 Disruptor (성능 향상) -->
        <dependency>
            <groupId>com.lmax</groupId>
            <artifactId>disruptor</artifactId>
        </dependency>
        
        <!-- JSON 로그 포맷 지원 (선택사항) -->
        <dependency>
            <groupId>org.apache.logging.log4j</groupId>
            <artifactId>log4j-layout-template-json</artifactId>
        </dependency>
        
        <!-- 기타 필요한 의존성들 -->
        <dependency>
            <groupId>org.springframework.boot</groupId>
            <artifactId>spring-boot-starter-data-jpa</artifactId>
            <exclusions>
                <exclusion>
                    <groupId>org.springframework.boot</groupId>
                    <artifactId>spring-boot-starter-logging</artifactId>
                </exclusion>
            </exclusions>
        </dependency>
    </dependencies>
    
    <build>
        <plugins>
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
        </plugins>
    </build>
</project>
```

## 📝 3. Application YAML 설정

### application.yml (기본 설정)
```yaml
spring:
  profiles:
    active: "@spring.profiles.active@"

# spring.application.name은 선택사항
# Spring Cloud나 Service Discovery 사용 시에만 필요
```

### application-dev.yml (개발 환경)
```yaml
spring:
  config:
    activate:
      on-profile: dev
    # Spring Boot 기본 옵션 사용
    additional-location: 
      - file:./src/main/resources/config/
      - classpath:config/
    import:
      - optional:file:./src/main/resources/config/dev-config.yml
      - optional:classpath:config/dev-config.yml
  
  # Spring Boot 기본 정적 리소스 설정
  web:
    resources:
      static-locations: 
        - file:./src/main/resources/static/
        - classpath:/static/
  
  # Spring Boot 기본 업로드 설정
  servlet:
    multipart:
      location: ./uploads
      max-file-size: 10MB

# 사용자 정의 설정 (필요한 경우에만)
app:
  data-path: ./src/main/resources/data

logging:
  level:
    com.example: DEBUG
  file:
    name: logs/app-dev.log
```

### application-prod.yml (운영 환경)
```yaml
spring:
  config:
    activate:
      on-profile: prod
    # Spring Boot 기본 옵션 사용
    additional-location: 
      - file:/app/config/
      - classpath:config/
    import:
      - optional:file:/app/config/prod-config.yml
      - optional:classpath:config/prod-config.yml

  # Spring Boot 기본 정적 리소스 설정
  web:
    resources:
      static-locations: classpath:/static/
  
  # Spring Boot 기본 업로드 설정
  servlet:
    multipart:
      location: /tmp
      max-file-size: 5MB

# 사용자 정의 설정 (필요한 경우에만)
app:
  data-path: /app/data

logging:
  level:
    root: INFO
  file:
    name: /app/logs/application.log
```

## 📝 4. Log4j2 고급 설정 파일들

### config/log4j2-default.xml (개발 환경용 - 향상됨)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="WARN">
    <Properties>
        <!-- 개발 환경 로그 경로 -->
        <Property name="LOG_PATH">./logs</Property>
        <Property name="LOG_FILE">app-dev</Property>
        <Property name="APP_NAME">${spring:spring.application.name:-module-a}</Property>
    </Properties>
    
    <Appenders>
        <!-- 콘솔 출력 (개발 환경에서 컬러 로그) -->
        <Console name="Console" target="SYSTEM_OUT">
            <PatternLayout pattern="%clr{%d{yyyy-MM-dd HH:mm:ss.SSS}}{faint} %clr{%5p} %clr{[%15.15t]}{faint} %clr{%-40.40c{1.}}{cyan} %clr{:}{faint} %m%n%xwEx"/>
        </Console>
        
        <!-- 파일 출력 -->
        <RollingFile name="RollingFile" fileName="${LOG_PATH}/${LOG_FILE}.log"
                     filePattern="${LOG_PATH}/${LOG_FILE}-%d{yyyy-MM-dd}-%i.log.gz">
            <PatternLayout pattern="%d{yyyy-MM-dd HH:mm:ss.SSS} %-5level [%thread] %logger{36} - %msg%n"/>
            <Policies>
                <TimeBasedTriggeringPolicy/>
                <SizeBasedTriggeringPolicy size="10MB"/>
            </Policies>
            <DefaultRolloverStrategy max="10"/>
        </RollingFile>
        
        <!-- 에러 전용 파일 -->
        <RollingFile name="ErrorFile" fileName="${LOG_PATH}/${LOG_FILE}-error.log"
                     filePattern="${LOG_PATH}/${LOG_FILE}-error-%d{yyyy-MM-dd}-%i.log.gz">
            <PatternLayout pattern="%d{yyyy-MM-dd HH:mm:ss.SSS} %-5level [%thread] %logger{36} - %msg%n"/>
            <ThresholdFilter level="ERROR" onMatch="ACCEPT" onMismatch="DENY"/>
            <Policies>
                <TimeBasedTriggeringPolicy/>
                <SizeBasedTriggeringPolicy size="10MB"/>
            </Policies>
            <DefaultRolloverStrategy max="5"/>
        </RollingFile>
        
        <!-- SQL 로그 전용 파일 (개발 시 유용) -->
        <RollingFile name="SqlFile" fileName="${LOG_PATH}/${LOG_FILE}-sql.log"
                     filePattern="${LOG_PATH}/${LOG_FILE}-sql-%d{yyyy-MM-dd}-%i.log.gz">
            <PatternLayout pattern="%d{HH:mm:ss.SSS} [%thread] %-5level %logger{36} - %msg%n"/>
            <Policies>
                <TimeBasedTriggeringPolicy/>
                <SizeBasedTriggeringPolicy size="10MB"/>
            </Policies>
            <DefaultRolloverStrategy max="3"/>
        </RollingFile>
    </Appenders>
    
    <Loggers>
        <!-- 애플리케이션 패키지별 로그 레벨 설정 -->
        <Logger name="com.example" level="DEBUG" additivity="false">
            <AppenderRef ref="Console"/>
            <AppenderRef ref="RollingFile"/>
            <AppenderRef ref="ErrorFile"/>
        </Logger>
        
        <!-- Spring Framework 로그 레벨 -->
        <Logger name="org.springframework" level="INFO" additivity="false">
            <AppenderRef ref="Console"/>
            <AppenderRef ref="RollingFile"/>
        </Logger>
        
        <!-- 데이터베이스 관련 로그 -->
        <Logger name="org.hibernate" level="INFO" additivity="false">
            <AppenderRef ref="Console"/>
            <AppenderRef ref="RollingFile"/>
        </Logger>
        
        <!-- SQL 로그 (개발 시 유용) -->
        <Logger name="org.hibernate.SQL" level="DEBUG" additivity="false">
            <AppenderRef ref="Console"/>
            <AppenderRef ref="SqlFile"/>
        </Logger>
        <Logger name="org.hibernate.type.descriptor.sql" level="TRACE" additivity="false">
            <AppenderRef ref="SqlFile"/>
        </Logger>
        
        <!-- HTTP 요청 로그 -->
        <Logger name="org.springframework.web.servlet.DispatcherServlet" level="DEBUG" additivity="false">
            <AppenderRef ref="Console"/>
        </Logger>
        
        <!-- Root Logger -->
        <Root level="INFO">
            <AppenderRef ref="Console"/>
            <AppenderRef ref="RollingFile"/>
            <AppenderRef ref="ErrorFile"/>
        </Root>
    </Loggers>
</Configuration>
```

### config/log4j2-prod.xml (운영 환경용 - 고성능)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="ERROR">
    <Properties>
        <!-- 운영 환경 로그 경로 -->
        <Property name="LOG_PATH">/app/logs</Property>
        <Property name="LOG_FILE">application</Property>
        <Property name="APP_NAME">${spring:spring.application.name:-module-a}</Property>
    </Properties>
    
    <Appenders>
        <!-- 콘솔 출력 (JSON 형태로 구조화된 로그) -->
        <Console name="Console" target="SYSTEM_OUT">
            <JsonTemplateLayout eventTemplateUri="classpath:EcsLayout.json">
                <EventTemplateAdditionalField key="service.name" value="${APP_NAME}"/>
                <EventTemplateAdditionalField key="service.environment" value="production"/>
            </JsonTemplateLayout>
        </Console>
        
        <!-- 일반 로그 파일 (비동기) -->
        <RollingFile name="RollingFile" fileName="${LOG_PATH}/${LOG_FILE}.log"
                     filePattern="${LOG_PATH}/${LOG_FILE}-%d{yyyy-MM-dd}-%i.log.gz">
            <JsonTemplateLayout eventTemplateUri="classpath:EcsLayout.json">
                <EventTemplateAdditionalField key="service.name" value="${APP_NAME}"/>
                <EventTemplateAdditionalField key="service.environment" value="production"/>
            </JsonTemplateLayout>
            <Policies>
                <TimeBasedTriggeringPolicy/>
                <SizeBasedTriggeringPolicy size="50MB"/>
            </Policies>
            <DefaultRolloverStrategy max="30"/>
        </RollingFile>
        
        <!-- 에러 전용 파일 -->
        <RollingFile name="ErrorFile" fileName="${LOG_PATH}/${LOG_FILE}-error.log"
                     filePattern="${LOG_PATH}/${LOG_FILE}-error-%d{yyyy-MM-dd}-%i.log.gz">
            <JsonTemplateLayout eventTemplateUri="classpath:EcsLayout.json">
                <EventTemplateAdditionalField key="service.name" value="${APP_NAME}"/>
                <EventTemplateAdditionalField key="service.environment" value="production"/>
                <EventTemplateAdditionalField key="log.level" value="ERROR"/>
            </JsonTemplateLayout>
            <ThresholdFilter level="ERROR" onMatch="ACCEPT" onMismatch="DENY"/>
            <Policies>
                <TimeBasedTriggeringPolicy/>
                <SizeBasedTriggeringPolicy size="50MB"/>
            </Policies>
            <DefaultRolloverStrategy max="10"/>
        </RollingFile>
        
        <!-- 성능 로그 -->
        <RollingFile name="PerfFile" fileName="${LOG_PATH}/${LOG_FILE}-perf.log"
                     filePattern="${LOG_PATH}/${LOG_FILE}-perf-%d{yyyy-MM-dd}-%i.log.gz">
            <PatternLayout pattern="%d{yyyy-MM-dd HH:mm:ss.SSS} %msg%n"/>
            <Policies>
                <TimeBasedTriggeringPolicy/>
                <SizeBasedTriggeringPolicy size="100MB"/>
            </Policies>
            <DefaultRolloverStrategy max="7"/>
        </RollingFile>
        
        <!-- 비동기 Appender (성능 향상) -->
        <AsyncAppender name="AsyncFile" bufferSize="2048">
            <AppenderRef ref="RollingFile"/>
            <includeLocation>false</includeLocation>
        </AsyncAppender>
        
        <AsyncAppender name="AsyncError" bufferSize="512">
            <AppenderRef ref="ErrorFile"/>
            <includeLocation>true</includeLocation>
        </AsyncAppender>
    </Appenders>
    
    <Loggers>
        <!-- 애플리케이션 로그 -->
        <Logger name="com.example" level="INFO" additivity="false">
            <AppenderRef ref="Console"/>
            <AppenderRef ref="AsyncFile"/>
            <AppenderRef ref="AsyncError"/>
        </Logger>
        
        <!-- Spring Framework 로그 -->
        <Logger name="org.springframework" level="WARN" additivity="false">
            <AppenderRef ref="AsyncFile"/>
        </Logger>
        
        <!-- Database 관련 로그 -->
        <Logger name="org.hibernate" level="WARN" additivity="false">
            <AppenderRef ref="AsyncFile"/>
        </Logger>
        
        <!-- 성능 로그 -->
        <Logger name="PERF" level="INFO" additivity="false">
            <AppenderRef ref="PerfFile"/>
        </Logger>
        
        <!-- 보안 관련 로그 -->
        <Logger name="org.springframework.security" level="WARN" additivity="false">
            <AppenderRef ref="Console"/>
            <AppenderRef ref="AsyncFile"/>
        </Logger>
        
        <!-- 성능에 영향을 주는 로그들은 레벨을 높게 설정 -->
        <Logger name="org.springframework.web" level="WARN"/>
        <Logger name="org.springframework.boot" level="INFO"/>
        <Logger name="com.zaxxer.hikari" level="WARN"/>
        
        <!-- Root Logger -->
        <Root level="INFO">
            <AppenderRef ref="Console"/>
            <AppenderRef ref="AsyncFile"/>
            <AppenderRef ref="AsyncError"/>
        </Root>
    </Loggers>
</Configuration>
```

### log4j2.xml (기본 설정 - Fallback용)
```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="WARN">
    <Appenders>
        <Console name="Console" target="SYSTEM_OUT">
            <PatternLayout pattern="%d{HH:mm:ss.SSS} [%t] %-5level %logger{36} - %msg%n"/>
        </Console>
    </Appenders>
    
    <Loggers>
        <Root level="INFO">
            <AppenderRef ref="Console"/>
        </Root>
    </Loggers>
</Configuration>
```

## 🏗️ 5. Configuration Properties 클래스 (선택사항)

```java
// 사용자 정의 설정이 필요한 경우에만 사용
@ConfigurationProperties(prefix = "app")
@Data
@Component
public class AppProperties {
    private String dataPath;
    private String logPath;
    
    // Spring Boot 기본 설정은 별도 주입받아 사용
}
```

## 🔨 6. Service 구현 (Log4j2 사용)

```java
@Service
@Slf4j  // Lombok의 @Slf4j는 Log4j2와도 호환됨
public class ResourceService {
    
    private final ResourceLoader resourceLoader;
    private final AppProperties appProperties; // 선택사항
    
    // Spring Boot 기본 업로드 설정 주입
    @Value("${spring.servlet.multipart.location}")
    private String uploadLocation;
    
    public ResourceService(ResourceLoader resourceLoader, 
                          @Autowired(required = false) AppProperties appProperties) {
        this.resourceLoader = resourceLoader;
        this.appProperties = appProperties;
    }
    
    // Spring Boot 표준 방식으로 리소스 로드
    public Resource loadConfigFile(String fileName) {
        log.info("Loading config file: {}", fileName);
        try {
            Resource resource = resourceLoader.getResource("classpath:config/" + fileName);
            log.debug("Config file loaded successfully: {}", resource.getURI());
            return resource;
        } catch (Exception e) {
            log.error("Failed to load config file: {}", fileName, e);
            throw new ResourceNotFoundException("Config file not found: " + fileName);
        }
    }
    
    // Spring Boot 표준 정적 리소스 접근
    public Resource loadStaticResource(String fileName) {
        log.debug("Loading static resource: {}", fileName);
        return resourceLoader.getResource("classpath:static/" + fileName);
    }
    
    // 업로드 경로는 Spring Boot 설정 사용
    public Path getUploadPath() {
        Path uploadPath = Paths.get(uploadLocation);
        log.info("Upload path resolved: {}", uploadPath.toAbsolutePath());
        return uploadPath;
    }
    
    // 사용자 정의 데이터 경로 (필요한 경우만)
    public Path getDataPath() {
        if (appProperties != null && appProperties.getDataPath() != null) {
            Path dataPath = Paths.get(appProperties.getDataPath());
            log.info("Data path resolved: {}", dataPath.toAbsolutePath());
            return dataPath;
        }
        // 기본값은 임시 디렉토리 사용
        Path defaultPath = Paths.get(System.getProperty("java.io.tmpdir"), "app-data");
        log.warn("Using default data path: {}", defaultPath.toAbsolutePath());
        return defaultPath;
    }
    
    // 로그 경로 확인 (디버깅용)
    @PostConstruct
    public void logConfiguration() {
        log.info("=== Application Configuration ===");
        log.info("Upload location: {}", uploadLocation);
        if (appProperties != null) {
            log.info("Data path: {}", appProperties.getDataPath());
            log.info("Log path: {}", appProperties.getLogPath());
        }
        log.info("================================");
    }
}

// 예외 클래스
class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) {
        super(message);
    }
}
```

## 🚀 7. 실행 방법 (Log4j2 포함)

### 개발 환경에서 실행
```bash
# Maven - default profile 자동 사용, Log4j2 설정 자동 로드
mvn spring-boot:run

# 로그 디렉토리 생성 확인
ls -la ./logs/

# JAR 실행
java -jar module-a.jar

# 특정 Log4j2 설정 파일 지정 (선택사항)
java -Dlogging.config=classpath:config/log4j2-default.xml -jar module-a.jar
```

### 운영 환경에서 실행
```bash
# Maven 빌드
mvn clean package

# 운영 환경 실행
java -jar target/module-a.jar --spring.profiles.active=prod

# 외부 Log4j2 설정 사용 (권장)
java -jar target/module-a.jar \
  --spring.profiles.active=prod \
  --logging.config=file:/app/config/log4j2-prod.xml

# 환경 변수 사용
export SPRING_PROFILES_ACTIVE=prod
export LOGGING_CONFIG=file:/app/config/log4j2-prod.xml
java -jar target/module-a.jar

# 시스템 프로퍼티로 로그 경로 오버라이드
java -jar target/module-a.jar \
  --spring.profiles.active=prod \
  -DLOG_PATH=/custom/log/path
```

### Docker 환경에서 실행
```dockerfile
FROM openjdk:17-jre-slim

# 로그 디렉토리 생성
RUN mkdir -p /app/logs /app/config

COPY target/app.jar /app/app.jar
COPY src/main/resources/config/log4j2-prod.xml /app/config/

WORKDIR /app
EXPOSE 8080

# 환경 변수로 설정
ENV SPRING_PROFILES_ACTIVE=prod
ENV LOGGING_CONFIG=file:/app/config/log4j2-prod.xml

ENTRYPOINT ["java", "-jar", "app.jar"]
```

```bash
# Docker 실행 예시
docker run -p 8080:8080 \
  -v /host/logs:/app/logs \
  -v /host/config:/app/config \
  -e SPRING_PROFILES_ACTIVE=prod \
  myapp
```

## ✅ 이 방법의 장점 (Log4j2 포함)

1. **최대한 단순**: Maven profiles 없이 Spring Boot profile만 사용
2. **고성능 로깅**: Log4j2의 비동기 로깅으로 성능 최적화
3. **환경별 로그 설정**: 개발/운영 환경에 맞는 로그 레벨과 출력 방식
4. **유연한 로그 관리**: 외부 설정 파일로 런타임에 로그 설정 변경 가능
5. **빌드 단순화**: 모든 환경에서 동일한 빌드 과정
6. **배포 유연성**: JAR 하나로 모든 환경에 배포 가능
7. **컨테이너 최적화**: Docker/Kubernetes 환경에서 로그 볼륨 마운트 지원
8. **모니터링 친화적**: 구조화된 로그로 로그 수집 시스템 연동 용이

## 🔧 8. Log4j2 추가 최적화 설정

### JVM 옵션 (성능 향상)
```bash
# 개발 환경
java -Xms512m -Xmx1g \
  -Dlog4j2.asyncLoggerConfigRingBufferSize=262144 \
  -Dlog4j2.asyncLoggerConfigWaitStrategy=Block \
  -jar module-a.jar

# 운영 환경 (고성능 설정)
java -Xms1g -Xmx2g \
  -server \
  -XX:+UseG1GC \
  -XX:MaxGCPauseMillis=100 \
  -Dlog4j2.contextSelector=org.apache.logging.log4j.core.async.AsyncLoggerContextSelector \
  -Dlog4j2.asyncLoggerConfigRingBufferSize=1048576 \
  -Dlog4j2.asyncLoggerConfigWaitStrategy=Yield \
  -DAsyncLogger.RingBufferSize=1048576 \
  -jar target/module-a.jar \
  --spring.profiles.active=prod
```

### Docker Compose 예시
```yaml
# docker-compose.yml
version: '3.8'
services:
  app:
    build: .
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      - LOGGING_CONFIG=file:/app/config/log4j2-prod.xml
      - LOG_PATH=/app/logs
    volumes:
      - ./logs:/app/logs
      - ./config:/app/config
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/actuator/health"]
      interval: 30s
      timeout: 10s
      retries: 3
```

### Kubernetes 설정 예시
```yaml
# k8s-deployment.yml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: spring-app
spec:
  template:
    spec:
      containers:
      - name: app
        image: myapp:latest
        env:
        - name: SPRING_PROFILES_ACTIVE
          value: "prod"
        - name: LOGGING_CONFIG
          value: "classpath:config/log4j2-prod.xml"
        volumeMounts:
        - name: log-volume
          mountPath: /app/logs
        resources:
          requests:
            memory: "512Mi"
            cpu: "250m"
          limits:
            memory: "1Gi"
            cpu: "500m"
      volumes:
      - name: log-volume
        emptyDir: {}
```

### 로그 모니터링을 위한 Actuator 설정
```yaml
# application-prod.yml에 추가
management:
  endpoints:
    web:
      exposure:
        include: health,info,loggers,metrics
  endpoint:
    loggers:
      enabled: true
    health:
      show-details: always
  metrics:
    export:
      prometheus:
        enabled: true

# 로그 레벨 동적 변경 API 사용 예시:
# curl -X POST http://localhost:8080/actuator/loggers/com.example -H "Content-Type: application/json" -d '{"configuredLevel": "DEBUG"}'
​```## 🏗️ 9. 성능 모니터링을 위한 Java 코드 예시

### PerformanceLogger.java (성능 측정)
​```java
@Component
@Slf4j
public class PerformanceLogger {
    
    private static final Logger perfLogger = LoggerFactory.getLogger("PERF");
    
    @EventListener
    public void handleContextRefresh(ContextRefreshedEvent event) {
        perfLogger.info("APPLICATION_STARTED - Context refresh completed");
    }
    
    // AOP를 이용한 메소드 성능 측정
    @Around("@annotation(Timed)")
    public Object logExecutionTime(ProceedingJoinPoint joinPoint) throws Throwable {
        long startTime = System.currentTimeMillis();
        String methodName = joinPoint.getSignature().getName();
        String className = joinPoint.getTarget().getClass().getSimpleName();
        
        try {
            Object result = joinPoint.proceed();
            long executionTime = System.currentTimeMillis() - startTime;
            
            perfLogger.info("METHOD_EXECUTION - {}.{} executed in {}ms", 
                className, methodName, executionTime);
            
            return result;
        } catch (Exception e) {
            long executionTime = System.currentTimeMillis() - startTime;
            perfLogger.error("METHOD_ERROR - {}.{} failed after {}ms: {}", 
                className, methodName, executionTime, e.getMessage());
            throw e;
        }
    }
}

// 성능 측정용 어노테이션
@Target(ElementType.METHOD)
@Retention(RetentionPolicy.RUNTIME)
public @interface Timed {
}
```

### RequestLoggingFilter.java (HTTP 요청 로깅)
```java
@Component
@Slf4j
public class RequestLoggingFilter implements Filter {
    
    private static final Logger accessLogger = LoggerFactory.getLogger("ACCESS");
    
    @Override
    public void doFilter(ServletRequest request, ServletResponse response, 
                        FilterChain chain) throws IOException, ServletException {
        
        if (request instanceof HttpServletRequest httpRequest && 
            response instanceof HttpServletResponse httpResponse) {
            
            long startTime = System.currentTimeMillis();
            String requestId = UUID.randomUUID().toString().substring(0, 8);
            
            // MDC에 요청 ID 설정 (로그 추적용)
            MDC.put("requestId", requestId);
            
            try {
                chain.doFilter(request, response);
            } finally {
                long executionTime = System.currentTimeMillis() - startTime;
                
                accessLogger.info("HTTP_REQUEST - {} {} - Status: {} - {}ms - RequestId: {}", 
                    httpRequest.getMethod(), 
                    httpRequest.getRequestURI(), 
                    httpResponse.getStatus(), 
                    executionTime,
                    requestId);
                
                // MDC 클리어
                MDC.clear();
            }
        } else {
            chain.doFilter(request, response);
        }
    }
}
```

### DatabaseConnectionLogger.java (DB 연결 모니터링)
```java
@Component
@Slf4j
public class DatabaseConnectionLogger {
    
    @Autowired
    private DataSource dataSource;
    
    @Scheduled(fixedRate = 60000) // 1분마다
    public void logConnectionPoolStatus() {
        if (dataSource instanceof HikariDataSource hikariDS) {
            HikariPoolMXBean poolBean = hikariDS.getHikariPoolMXBean();
            
            log.info("DB_POOL_STATUS - Active: {}, Idle: {}, Waiting: {}, Total: {}", 
                poolBean.getActiveConnections(),
                poolBean.getIdleConnections(), 
                poolBean.getThreadsAwaitingConnection(),
                poolBean.getTotalConnections());
        }
    }
}
```

## 🔧 10. 로그 집중화 및 분석 도구 연동

### ELK Stack 연동을 위한 Filebeat 설정
```yaml
# filebeat.yml
filebeat.inputs:
- type: log
  enabled: true
  paths:
    - /app/logs/application*.log
  fields:
    service: spring-boot-app
    environment: production
  fields_under_root: true
  multiline.pattern: '^\d{4}-\d{2}-\d{2}'
  multiline.negate: true
  multiline.match: after

output.elasticsearch:
  hosts: ["elasticsearch:9200"]
  index: "spring-app-logs-%{+yyyy.MM.dd}"

processors:
- add_docker_metadata:
    host: "unix:///var/run/docker.sock"
```

### Logstash 파이프라인 설정
```ruby
# logstash.conf
input {
  beats {
    port => 5044
  }
}

filter {
  if [fields][service] == "spring-boot-app" {
    grok {
      match => { 
        "message" => "%{TIMESTAMP_ISO8601:timestamp} %{LOGLEVEL:level} \[%{DATA:thread}\] %{DATA:logger} - %{GREEDYDATA:log_message}" 
      }
    }
    
    date {
      match => [ "timestamp", "yyyy-MM-dd HH:mm:ss.SSS" ]
    }
    
    if [log_message] =~ /^HTTP_REQUEST/ {
      mutate { add_tag => [ "http_access" ] }
    }
    
    if [log_message] =~ /^METHOD_EXECUTION/ {
      mutate { add_tag => [ "performance" ] }
    }
  }
}

output {
  elasticsearch {
    hosts => ["elasticsearch:9200"]
    index => "spring-app-logs-%{+YYYY.MM.dd}"
  }
}
```

### Prometheus 메트릭 연동
```java
@RestController
@Slf4j
public class MetricsController {
    
    private final MeterRegistry meterRegistry;
    private final Counter httpRequestCounter;
    private final Timer httpRequestTimer;
    
    public MetricsController(MeterRegistry meterRegistry) {
        this.meterRegistry = meterRegistry;
        this.httpRequestCounter = Counter.builder("http_requests_total")
            .description("Total HTTP requests")
            .register(meterRegistry);
        this.httpRequestTimer = Timer.builder("http_request_duration")
            .description("HTTP request duration")
            .register(meterRegistry);
    }
    
    @EventListener
    public void handleHttpRequest(HttpServletRequest request, HttpServletResponse response) {
        httpRequestCounter.increment(
            Tags.of(
                "method", request.getMethod(),
                "status", String.valueOf(response.getStatus())
            )
        );
    }
}
```

## ⚠️ 주의사항 및 베스트 프랙티스

### 1. 보안 고려사항
```xml
<!-- 민감한 정보 필터링 -->
<PatternLayout pattern="%d{yyyy-MM-dd HH:mm:ss.SSS} %-5level [%thread] %logger{36} - %replace{%msg}{password=\w+}{password=***}%n"/>
```

### 2. 성능 최적화
```java
// 로그 레벨 체크로 성능 향상
if (log.isDebugEnabled()) {
    log.debug("Heavy computation result: {}", expensiveOperation());
}

// 구조화된 로깅 사용
log.info("User action - userId: {}, action: {}, result: {}", userId, action, result);
```

### 3. 로그 보관 정책
```xml
<!-- 운영 환경에서 로그 보관 정책 -->
<DefaultRolloverStrategy max="30">
  <Delete basePath="/app/logs" maxDepth="1">
    <IfFileName glob="application-*.log.gz"/>
    <IfLastModified age="90d"/>
  </Delete>
</DefaultRolloverStrategy>
```

### 4. 디스크 공간 모니터링
```java
@Component
@Slf4j
public class DiskSpaceMonitor {
    
    @Value("${app.log-path:/app/logs}")
    private String logPath;
    
    @Scheduled(fixedRate = 300000) // 5분마다
    public void checkDiskSpace() {
        File logDir = new File(logPath);
        long freeSpace = logDir.getFreeSpace();
        long totalSpace = logDir.getTotalSpace();
        double usagePercent = ((double)(totalSpace - freeSpace) / totalSpace) * 100;
        
        if (usagePercent > 80) {
            log.warn("DISK_SPACE_WARNING - Log directory usage: {:.2f}%", usagePercent);
        }
        
        log.debug("DISK_SPACE_INFO - Free: {}MB, Total: {}MB, Usage: {:.2f}%", 
            freeSpace / 1024 / 1024, 
            totalSpace / 1024 / 1024, 
            usagePercent);
    }
}
```

## ✅ 최종 장점 및 권장사항

1. **환경별 로그 설정 분리**: 개발과 운영 환경에 최적화된 로그 설정
2. **고성능 비동기 로깅**: Disruptor를 통한 성능 최적화
3. **구조화된 로그**: JSON 형태로 로그 분석 도구 연동 용이
4. **통합 모니터링**: 메트릭과 로그를 통한 종합적인 애플리케이션 모니터링
5. **확장 가능한 구조**: ELK Stack, Prometheus 등 모니터링 도구와 쉬운 연동
6. **보안 강화**: 민감한 정보 필터링 및 안전한 로그 관리
7. **운영 효율성**: 자동화된 로그 로테이션 및 디스크 공간 관리

이 설정을 통해 Spring Boot 3.5.4 멀티모듈 프로젝트에서 Log4j2를 효과적으로 활용하면서도 운영 환경에서 안정적이고 고성능의 로깅 시스템을 구축할 수 있습니다.

## ⚠️ 주의사항

- 개발 환경에서만 절대 경로 사용
- 운영 환경에서는 반드시 classpath 사용  
- 외부 설정 파일은 optional로 설정
- 민감한 정보는 환경 변수나 외부 설정 파일 사용

이 방법이 Spring Boot 멀티모듈 프로젝트에서 가장 안전하고 표준적인 접근법입니다.