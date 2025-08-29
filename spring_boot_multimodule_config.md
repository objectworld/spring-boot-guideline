# Spring Boot 멀티모듈 권장 설정 방법

## 🎯 권장 접근법: Spring Profile + Classpath 기반

가장 안전하고 표준적인 방법은 **모든 환경에서 classpath를 기본으로 사용**하고, **필요시 외부 설정을 추가**하는 것입니다. 이 방법은 **Fat-jar, Jib 컨테이너, IDE 실행** 등 모든 실행 방식에서 동일하게 작동합니다.

## 📁 프로젝트 구조 (Log4j2 포함)

```
parent-project/
├── pom.xml (parent)
└── module-a/
    ├── pom.xml
    └── src/main/resources/
        ├── application.yml
        ├── application-dev.yml (개발 환경)
        ├── application-prod.yml (운영 환경)
        ├── data/
        │   └── app-data.xml (공통 설정 정보)
        ├── config/
        │   ├── log4j2-dev.xml (개발용)
        │   └── log4j2-prod.xml (운영용)
        └── log4j2.xml (기본 설정, 선택사항)
```

## 1. Parent POM 설정 (Log4j2 버전 관리)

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
    
    <modules>
        <module>module-a</module>
    </modules>
</project>
```

## 2. Child 모듈 POM 설정

```xml
<project>
    <parent>
        <groupId>com.example</groupId>
        <artifactId>parent-project</artifactId>
        <version>1.0.0</version>
    </parent>
    
    <artifactId>module-a</artifactId>
    
    <properties>
        <jib.version>3.4.0</jib.version>
    </properties>
    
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
            <!-- Spring Boot Maven Plugin (Fat-jar 빌드용) -->
            <plugin>
                <groupId>org.springframework.boot</groupId>
                <artifactId>spring-boot-maven-plugin</artifactId>
            </plugin>
            
            <!-- Jib Plugin (컨테이너 이미지 빌드용) -->
            <plugin>
                <groupId>com.google.cloud.tools</groupId>
                <artifactId>jib-maven-plugin</artifactId>
                <version>${jib.version}</version>
                <configuration>
                    <from>
                        <image>eclipse-temurin:17-jre</image>
                    </from>
                    <to>
                        <image>myregistry/module-a:${project.version}</image>
                        <tags>
                            <tag>latest</tag>
                            <tag>${project.version}</tag>
                        </tags>
                    </to>
                    <container>
                        <mainClass>com.example.ModuleAApplication</mainClass>
                        <user>1000:1000</user>
                        <workingDirectory>/app</workingDirectory>
                        <ports>
                            <port>8080</port>
                        </ports>
                        <environment>
                            <SPRING_PROFILES_ACTIVE>prod</SPRING_PROFILES_ACTIVE>
                            <LOGGING_CONFIG>classpath:config/log4j2-prod.xml</LOGGING_CONFIG>
                        </environment>
                        <jvmFlags>
                            <jvmFlag>-server</jvmFlag>
                            <jvmFlag>-Xms1g</jvmFlag>
                            <jvmFlag>-Xmx2g</jvmFlag>
                            <jvmFlag>-XX:+UseG1GC</jvmFlag>
                            <jvmFlag>-XX:MaxGCPauseMillis=100</jvmFlag>
                            <!-- Log4j2 비동기 최적화 -->
                            <jvmFlag>-Dlog4j2.contextSelector=org.apache.logging.log4j.core.async.AsyncLoggerContextSelector</jvmFlag>
                            <jvmFlag>-DAsyncLogger.RingBufferSize=1048576</jvmFlag>
                        </jvmFlags>
                        <labels>
                            <com.example.service>module-a</com.example.service>
                            <com.example.version>${project.version}</com.example.version>
                        </labels>
                        <creationTime>USE_CURRENT_TIMESTAMP</creationTime>
                    </container>
                </configuration>
            </plugin>
        </plugins>
    </build>
</project>
```

## 3. Application YAML 설정

### application.yml (기본 설정)

```yaml
spring:
  profiles:
    active: dev
  # 기본 Log4j2 설정
  logging:
    config: classpath:log4j2.xml

# 애플리케이션 기본 설정
app:
  name: module-a
  version: 1.0.0
```

### application-dev.yml (개발 환경)

```yaml
spring:
  config:
    activate:
      on-profile: dev

# Log4j2 설정 오버라이드
logging:
  config: classpath:config/log4j2-dev.xml
  level:
    com.example: DEBUG
    org.springframework: INFO
    org.hibernate.SQL: DEBUG
    org.hibernate.type.descriptor.sql: TRACE

# 사용자 정의 설정
app:
  data:
    path: classpath:data/app-data.xml
    base-dir: ./data
  upload:
    path: ./uploads
    max-file-size: 10MB

# 개발용 데이터베이스 설정
spring:
  datasource:
    url: jdbc:h2:mem:devdb
    username: sa
    password: 
    driver-class-name: org.h2.Driver
  h2:
    console:
      enabled: true
  jpa:
    hibernate:
      ddl-auto: create-drop
    show-sql: true
```

### application-prod.yml (운영 환경)

```yaml
spring:
  config:
    activate:
      on-profile: prod

# Log4j2 설정 오버라이드
logging:
  config: classpath:config/log4j2-prod.xml
  level:
    root: INFO
    com.example: INFO
    org.springframework: WARN

# 사용자 정의 설정
app:
  data:
    path: classpath:data/app-data.xml
    base-dir: /app/data
  upload:
    path: /app/uploads
    max-file-size: 5MB

# 운영용 데이터베이스 설정 (외부 설정 파일 참조)
spring:
  config:
    import:
      - optional:file:/app/config/database.yml
      - optional:file:/app/config/security.yml
```

## 4. Log4j2 설정 파일들

### log4j2.xml (기본 설정 - Fallback용)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="WARN">
    <Properties>
        <Property name="LOG_PATH">./logs</Property>
        <Property name="APP_NAME">module-a</Property>
    </Properties>
    
    <Appenders>
        <Console name="Console" target="SYSTEM_OUT">
            <PatternLayout pattern="%d{HH:mm:ss.SSS} [%t] %-5level %logger{36} - %msg%n"/>
        </Console>
        
        <RollingFile name="RollingFile" fileName="${LOG_PATH}/${APP_NAME}.log"
                     filePattern="${LOG_PATH}/${APP_NAME}-%d{yyyy-MM-dd}-%i.log.gz">
            <PatternLayout pattern="%d{yyyy-MM-dd HH:mm:ss.SSS} %-5level [%thread] %logger{36} - %msg%n"/>
            <Policies>
                <TimeBasedTriggeringPolicy/>
                <SizeBasedTriggeringPolicy size="10MB"/>
            </Policies>
            <DefaultRolloverStrategy max="5"/>
        </RollingFile>
    </Appenders>
    
    <Loggers>
        <Root level="INFO">
            <AppenderRef ref="Console"/>
            <AppenderRef ref="RollingFile"/>
        </Root>
    </Loggers>
</Configuration>
```

### config/log4j2-dev.xml (개발 환경용)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="WARN">
    <Properties>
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

### config/log4j2-prod.xml (운영 환경용)

```xml
<?xml version="1.0" encoding="UTF-8"?>
<Configuration status="ERROR">
    <Properties>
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
        
        <!-- Root Logger -->
        <Root level="INFO">
            <AppenderRef ref="Console"/>
            <AppenderRef ref="AsyncFile"/>
            <AppenderRef ref="AsyncError"/>
        </Root>
    </Loggers>
</Configuration>
```

## 5. 범용 리소스 로딩을 위한 Service 클래스

```java
@Service
@Slf4j
public class ResourceService {
    
    private final ResourceLoader resourceLoader;
    
    @Value("${app.data.path:classpath:data/app-data.xml}")
    private String appDataPath;
    
    @Value("${app.data.base-dir:./data}")
    private String baseDir;
    
    public ResourceService(ResourceLoader resourceLoader) {
        this.resourceLoader = resourceLoader;
    }
    
    /**
     * ClassPath 기반으로 리소스를 로드합니다.
     * Fat-jar, Jib 컨테이너, IDE 실행 등 모든 환경에서 동일하게 작동합니다.
     */
    public Resource loadAppDataResource() {
        log.info("Loading app data from: {}", appDataPath);
        try {
            Resource resource = resourceLoader.getResource(appDataPath);
            if (!resource.exists()) {
                throw new ResourceNotFoundException("App data file not found: " + appDataPath);
            }
            log.debug("App data loaded successfully: {}", resource.getDescription());
            return resource;
        } catch (Exception e) {
            log.error("Failed to load app data from: {}", appDataPath, e);
            throw new ResourceNotFoundException("Failed to load app data: " + appDataPath, e);
        }
    }
    
    /**
     * 설정 파일을 로드합니다.
     */
    public Resource loadConfigFile(String fileName) {
        String configPath = "classpath:config/" + fileName;
        log.info("Loading config file: {}", configPath);
        try {
            Resource resource = resourceLoader.getResource(configPath);
            if (!resource.exists()) {
                throw new ResourceNotFoundException("Config file not found: " + configPath);
            }
            return resource;
        } catch (Exception e) {
            log.error("Failed to load config file: {}", configPath, e);
            throw new ResourceNotFoundException("Config file not found: " + fileName, e);
        }
    }
    
    /**
     * 외부 데이터 디렉토리에 파일을 저장합니다.
     */
    public Path saveToDataDirectory(String fileName, byte[] content) {
        try {
            Path dataDir = Paths.get(baseDir);
            if (!Files.exists(dataDir)) {
                Files.createDirectories(dataDir);
                log.info("Created data directory: {}", dataDir.toAbsolutePath());
            }
            
            Path filePath = dataDir.resolve(fileName);
            Files.write(filePath, content);
            log.info("File saved to: {}", filePath.toAbsolutePath());
            return filePath;
        } catch (IOException e) {
            log.error("Failed to save file: {}", fileName, e);
            throw new RuntimeException("Failed to save file: " + fileName, e);
        }
    }
    
    /**
     * 실행 환경별 리소스 경로 정보를 로그에 출력합니다.
     */
    @PostConstruct
    public void logResourcePaths() {
        log.info("=== Resource Configuration ===");
        log.info("App data path: {}", appDataPath);
        log.info("Base directory: {}", baseDir);
        
        // 실행 환경 감지
        String executionMode = detectExecutionMode();
        log.info("Execution mode: {}", executionMode);
        
        try {
            Resource appData = resourceLoader.getResource(appDataPath);
            log.info("App data exists: {}", appData.exists());
            if (appData.exists()) {
                String uri = appData.getURI().toString();
                log.info("App data URI: {}", uri);
                
                // URI 패턴으로 실행 환경 구분
                if (uri.contains("jar:file:") && uri.contains("BOOT-INF")) {
                    log.info("Resource access: Fat-jar execution detected");
                } else if (uri.startsWith("file:") && uri.contains("/app/resources/")) {
                    log.info("Resource access: Jib container execution detected");
                } else if (uri.startsWith("file:") && uri.contains("/target/classes/")) {
                    log.info("Resource access: IDE/Maven execution detected");
                } else {
                    log.info("Resource access: Generic classpath execution");
                }
            }
        } catch (Exception e) {
            log.warn("Cannot resolve app data URI: {}", e.getMessage());
        }
        
        // Classpath 정보
        String classpath = System.getProperty("java.class.path");
        if (classpath.length() > 200) {
            log.info("Classpath (truncated): {}...", classpath.substring(0, 200));
        } else {
            log.info("Classpath: {}", classpath);
        }
        
        // Working directory
        String workingDir = System.getProperty("user.dir");
        log.info("Working directory: {}", workingDir);
        log.info("==============================");
    }
    
    /**
     * 실행 환경을 감지합니다.
     */
    private String detectExecutionMode() {
        String classpath = System.getProperty("java.class.path");
        
        if (classpath.contains("BOOT-INF")) {
            return "Fat-jar";
        } else if (classpath.contains("/app/libs/") || classpath.contains("/app/classes")) {
            return "Jib Container";
        } else if (classpath.contains("/target/classes")) {
            return "IDE/Maven";
        } else {
            return "Unknown";
        }
    }
}

// 예외 클래스
class ResourceNotFoundException extends RuntimeException {
    public ResourceNotFoundException(String message) {
        super(message);
    }
    
    public ResourceNotFoundException(String message, Throwable cause) {
        super(message, cause);
    }
}
```

## 6. Configuration Properties 클래스

```java
@ConfigurationProperties(prefix = "app")
@Data
@Component
public class AppProperties {
    
    /**
     * 애플리케이션 기본 정보
     */
    private String name = "module-a";
    private String version = "1.0.0";
    
    /**
     * 데이터 관련 설정
     */
    private Data data = new Data();
    
    /**
     * 업로드 관련 설정
     */
    private Upload upload = new Upload();
    
    @Data
    public static class Data {
        private String path = "classpath:data/app-data.xml";
        private String baseDir = "./data";
    }
    
    @Data
    public static class Upload {
        private String path = "./uploads";
        private String maxFileSize = "10MB";
    }
}
```

## 7. 실행 방법 (다중 배포 전략)

### 개발 환경에서 실행

#### IDE 실행 (IntelliJ IDEA/Eclipse)

```
Main class: com.example.ModuleAApplication
VM options: -Dspring.profiles.active=dev
Program arguments: --logging.level.com.example=DEBUG
Working directory: $MODULE_WORKING_DIR$
Use classpath of module: module-a
```

#### Maven 실행

```bash
# Maven Spring Boot 플러그인 사용 (권장)
mvn spring-boot:run -Dspring-boot.run.profiles=dev

# 기본값으로 실행 (application.yml에서 dev 설정됨)
mvn spring-boot:run

# JVM 옵션과 함께 실행
mvn spring-boot:run \
  -Dspring-boot.run.profiles=dev \
  -Dspring-boot.run.jvmArguments="-Xmx1g -Dlogging.level.com.example=DEBUG"
```

### Fat-jar 실행 (전통적인 방식)

#### 빌드 및 실행

```bash
# Maven 빌드 (Fat-jar 생성)
mvn clean package

# 로컬 실행
java -jar target/module-a-1.0.0.jar

# 운영 환경 실행
java -jar target/module-a-1.0.0.jar --spring.profiles.active=prod

# 특정 Log4j2 설정 파일 지정
java -Dlogging.config=classpath:config/log4j2-prod.xml \
     -jar target/module-a-1.0.0.jar --spring.profiles.active=prod
```

#### Fat-jar JVM 최적화

```bash
# 운영 환경 최적화 실행
java -server \
  -Xms1g -Xmx2g \
  -XX:+UseG1GC \
  -XX:MaxGCPauseMillis=100 \
  -Dlog4j2.contextSelector=org.apache.logging.log4j.core.async.AsyncLoggerContextSelector \
  -Dlog4j2.asyncLoggerConfigRingBufferSize=1048576 \
  -jar target/module-a-1.0.0.jar \
  --spring.profiles.active=prod
```

### Jib 컨테이너 실행 (권장 컨테이너 방식)

#### 로컬 Docker 빌드

```bash
# Jib으로 Docker 데몬에 이미지 빌드
mvn jib:dockerBuild

# 로컬에서 컨테이너 실행
docker run -p 8080:8080 \
  -e SPRING_PROFILES_ACTIVE=prod \
  -v /host/logs:/app/logs \
  -v /host/data:/app/data \
  myregistry/module-a:1.0.0

# 개발 환경으로 실행
docker run -p 8080:8080 \
  -e SPRING_PROFILES_ACTIVE=dev \
  -e LOGGING_CONFIG=classpath:config/log4j2-dev.xml \
  myregistry/module-a:1.0.0
```

#### 레지스트리에 직접 빌드 및 배포

```bash
# Docker 없이 직접 레지스트리에 푸시
mvn jib:build

# 특정 태그로 빌드
mvn jib:build -Djib.to.tags=v1.0.0,latest

# 다른 베이스 이미지 사용
mvn jib:build -Djib.from.image=amazoncorretto:17-al2-jre

# 인증 정보와 함께 빌드
mvn jib:build \
  -Djib.to.auth.username=$REGISTRY_USERNAME \
  -Djib.to.auth.password=$REGISTRY_PASSWORD
```

#### Jib 환경 변수 설정

```bash
# 환경 변수로 설정 오버라이드
docker run -p 8080:8080 \
  -e SPRING_PROFILES_ACTIVE=prod \
  -e LOGGING_CONFIG=classpath:config/log4j2-prod.xml \
  -e APP_DATA_BASE_DIR=/app/data \
  -e JAVA_OPTS="-Xms2g -Xmx4g" \
  myregistry/module-a:latest
```

### 실행 방식별 리소스 경로 비교

| 실행 방식 | app-data.xml 실제 경로 | 접근 방법 |
|-----------|------------------------|-----------|
| IDE 실행 | `file:/project/module-a/target/classes/data/app-data.xml` | `classpath:data/app-data.xml` ✅ |
| Maven 실행 | `file:/project/module-a/target/classes/data/app-data.xml` | `classpath:data/app-data.xml` ✅ |
| Fat-jar 실행 | `jar:file:/app.jar!/BOOT-INF/classes!/data/app-data.xml` | `classpath:data/app-data.xml` ✅ |
| Jib 컨테이너 | `file:/app/resources/data/app-data.xml` | `classpath:data/app-data.xml` ✅ |

### 환경별 권장 실행 방식

```bash
# 🔧 개발 환경
mvn spring-boot:run                    # ✅ 최고 추천 (Hot reload 지원)
# 또는 IDE에서 직접 실행             # ✅ 디버깅 시 추천

# 🧪 테스트 환경  
java -jar target/module-a.jar         # ✅ 로컬 테스트용
mvn jib:dockerBuild && docker run...  # ✅ 컨테이너 테스트용

# 🚀 운영 환경 (컨테이너)
mvn jib:build                          # ✅ 컨테이너 환경 최고 추천
docker run myregistry/module-a:latest # (빠른 시작, 레이어 캐싱)

# 🚀 운영 환경 (일반 서버)
java -jar target/module-a.jar         # ✅ VM/물리서버 환경 추천
```

## 8. Docker 및 컨테이너 배포 전략

### Fat-jar vs Jib 배포 방식 비교

#### 실행 방식 차이점

**Fat-jar 방식 (Spring Boot Loader)**
```
📦 app.jar
├── BOOT-INF/
│   ├── classes/ (애플리케이션 클래스)
│   ├── lib/ (의존성 라이브러리들)
│   └── classpath.idx
├── META-INF/
└── org/springframework/boot/loader/ (Boot Loader)

실행: java -jar app.jar
```

**Jib 방식 (레이어드 컨테이너)**
```
🐳 Container Layers
├── Base Layer: JRE
├── Dependencies Layer: /app/libs/*.jar
├── Resources Layer: /app/resources/
└── Classes Layer: /app/classes/

실행: java -cp '/app/libs/*:/app/resources:/app/classes' MainClass
```

#### 성능 및 효율성 비교

| Metric | Fat-jar | Jib Container |
|--------|---------|---------------|
| 빌드 속도 | 보통 | 빠름 (레이어 캐싱) |
| 이미지 크기 | 큰편 | 작음 (레이어 최적화) |
| 시작 시간 | 보통 | 빠름 (클래스로딩 최적화) |
| 업데이트 효율성 | 전체 재배포 | 변경된 레이어만 |
| 메모리 사용량 | 높음 | 낮음 (Shared 라이브러리) |
| 디버깅 편의성 | 어려움 | 쉬움 (레이어별 분석) |

### Jib 고급 설정

#### 프로덕션 최적화 Jib 설정

```xml
<plugin>
    <groupId>com.google.cloud.tools</groupId>
    <artifactId>jib-maven-plugin</artifactId>
    <configuration>
        <!-- 베이스 이미지 최적화 -->
        <from>
            <image>gcr.io/distroless/java17-debian11</image>
            <!-- 또는 <image>eclipse-temurin:17-jre-alpine</image> -->
        </from>
        
        <!-- 레이어 캐싱 최적화 -->
        <containerizingMode>packaged</containerizingMode>
        
        <!-- 커스텀 파일 추가 -->
        <extraDirectories>
            <paths>
                <path>
                    <from>src/main/jib</from>
                    <into>/app/config</into>
                </path>
            </paths>
        </extraDirectories>
        
        <!-- 고급 컨테이너 설정 -->
        <container>
            <mainClass>com.example.ModuleAApplication</mainClass>
            <args>
                <arg>--spring.profiles.active=prod</arg>
            </args>
            
            <!-- 보안 설정 -->
            <user>1000:1000</user>
            <runAsNonRoot>true</runAsNonRoot>
            
            <!-- 볼륨 설정 -->
            <volumes>
                <volume>/app/logs</volume>
                <volume>/app/data</volume>
            </volumes>
            
            <!-- 환경 변수 -->
            <environment>
                <SPRING_PROFILES_ACTIVE>prod</SPRING_PROFILES_ACTIVE>
                <LOGGING_CONFIG>classpath:config/log4j2-prod.xml</LOGGING_CONFIG>
                <APP_DATA_PATH>classpath:data/app-data.xml</APP_DATA_PATH>
            </environment>
            
            <!-- JVM 최적화 -->
            <jvmFlags>
                <!-- 메모리 설정 -->
                <jvmFlag>-server</jvmFlag>
                <jvmFlag>-Xms1g</jvmFlag>
                <jvmFlag>-Xmx2g</jvmFlag>
                <jvmFlag>-XX:NewRatio=1</jvmFlag>
                <jvmFlag>-XX:MaxMetaspaceSize=256m</jvmFlag>
                
                <!-- GC 최적화 -->
                <jvmFlag>-XX:+UseG1GC</jvmFlag>
                <jvmFlag>-XX:MaxGCPauseMillis=100</jvmFlag>
                <jvmFlag>-XX:G1HeapRegionSize=16m</jvmFlag>
                
                <!-- Log4j2 비동기 최적화 -->
                <jvmFlag>-Dlog4j2.contextSelector=org.apache.logging.log4j.core.async.AsyncLoggerContextSelector</jvmFlag>
                <jvmFlag>-DAsyncLogger.RingBufferSize=1048576</jvmFlag>
                <jvmFlag>-Dlog4j2.asyncLoggerConfigRingBufferSize=1048576</jvmFlag>
                
                <!-- 네트워킹 최적화 -->
                <jvmFlag>-Djava.net.preferIPv4Stack=true</jvmFlag>
                <jvmFlag>-Dnetworkaddress.cache.ttl=60</jvmFlag>
            </jvmFlags>
            
            <!-- 컨테이너 라벨 -->
            <labels>
                <org.opencontainers.image.title>module-a</org.opencontainers.image.title>
                <org.opencontainers.image.version>${project.version}</org.opencontainers.image.version>
                <org.opencontainers.image.description>Spring Boot Multi-Module Application</org.opencontainers.image.description>
                <com.example.service>module-a</com.example.service>
                <com.example.build-time>${maven.build.timestamp}</com.example.build-time>
            </labels>
            
            <!-- 시작 시간 최적화 -->
            <creationTime>USE_CURRENT_TIMESTAMP</creationTime>
        </container>
        
        <!-- 빌드 성능 최적화 -->
        <allowInsecureRegistries>false</allowInsecureRegistries>
        <useOnlyProjectCache>false</useOnlyProjectCache>
    </configuration>
</plugin>
```

### Docker Compose 배포

#### docker-compose.yml (Jib 최적화)

```yaml
version: '3.8'

services:
  spring-app:
    image: myregistry/module-a:latest
    ports:
      - "8080:8080"
    environment:
      - SPRING_PROFILES_ACTIVE=prod
      - LOGGING_CONFIG=classpath:config/log4j2-prod.xml
      - APP_DATA_PATH=classpath:data/app-data.xml
      - JAVA_OPTS=-Xms2g -Xmx4g
    volumes:
      # Jib 컨테이너의 볼륨 마운트
      - app-logs:/app/logs
      - app-data:/app/data
      - ./external-config:/app/external-config:ro
    networks:
      - app-network
    depends_on:
      - database
    restart: unless-stopped
    
    # Jib 컨테이너 헬스체크
    healthcheck:
      test: ["CMD", "curl", "-f", "http://localhost:8080/actuator/health"]
      interval: 30s
      timeout: 10s
      retries: 3
      start_period: 60s
    
    # 리소스 제한 (Jib 최적화에 맞춰 조정)
    deploy:
      resources:
        limits:
          cpus: '1.0'
          memory: 2G
        reservations:
          cpus: '0.5'
          memory: 1G

  database:
    image: postgres:15-alpine
    environment:
      - POSTGRES_DB=appdb
      - POSTGRES_USER=appuser
      - POSTGRES_PASSWORD=apppass
    volumes:
      - postgres-data:/var/lib/postgresql/data
    networks:
      - app-network

volumes:
  app-logs:
  app-data:
  postgres-data:

networks:
  app-network:
    driver: bridge
```

## 9. 성능 모니터링 및 검증

### 실행 환경 검증 컴포넌트

```java
@Component
@Slf4j 
@Profile("prod") // 운영 환경에서만 활성화
public class ContainerEnvironmentValidator {
    
    @Autowired
    private ResourceLoader resourceLoader;
    
    @EventListener
    public void handleApplicationReady(ApplicationReadyEvent event) {
        log.info("=== Container Environment Validation ===");
        
        validateExecutionEnvironment();
        validateContainerResources();
        validateJvmSettings();
        validateNetworking();
        
        log.info("=== Container Validation Completed ===");
    }
    
    private void validateExecutionEnvironment() {
        // 실행 환경 감지
        String classpath = System.getProperty("java.class.path");
        boolean isJibContainer = classpath.contains("/app/libs/") || 
                               classpath.contains("/app/resources") ||
                               classpath.contains("/app/classes");
        boolean isFatJar = classpath.contains("BOOT-INF");
        
        log.info("Jib container execution: {}", isJibContainer);
        log.info("Fat-jar execution: {}", isFatJar);
        log.info("Working directory: {}", System.getProperty("user.dir"));
        log.info("Java version: {}", System.getProperty("java.version"));
        log.info("Container user: {}", System.getProperty("user.name"));
        
        // 클래스패스 구성 확인
        String[] classpathEntries = classpath.split(":");
        log.info("Classpath entries count: {}", classpathEntries.length);
        
        if (isJibContainer) {
            for (String entry : classpathEntries) {
                if (entry.contains("/app/")) {
                    log.debug("Jib classpath entry: {}", entry);
                }
            }
        }
    }
    
    private void validateContainerResources() {
        // 필수 리소스 검증
        String[] requiredResources = {
            "classpath:data/app-data.xml",
            "classpath:config/log4j2-prod.xml",
            "classpath:application-prod.yml"
        };
        
        for (String resourcePath : requiredResources) {
            try {
                Resource resource = resourceLoader.getResource(resourcePath);
                if (resource.exists()) {
                    String uri = resource.getURI().toString();
                    log.info("✅ Resource validated: {} -> {}", resourcePath, uri);
                    
                    // 환경별 경로 패턴 검증
                    if (uri.startsWith("file:/app/resources/") || 
                        uri.startsWith("file:/app/classes/")) {
                        log.info("   Jib layer structure confirmed");
                    } else if (uri.contains("jar:file:") && uri.contains("BOOT-INF")) {
                        log.info("   Fat-jar structure confirmed");
                    }
                } else {
                    log.error("❌ Required resource missing: {}", resourcePath);
                }
            } catch (Exception e) {
                log.error("⚠️ Resource validation failed: {}", resourcePath, e);
            }
        }
    }
    
    private void validateJvmSettings() {
        Runtime runtime = Runtime.getRuntime();
        long maxMemory = runtime.maxMemory();
        long totalMemory = runtime.totalMemory();
        long freeMemory = runtime.freeMemory();
        
        log.info("JVM Memory - Max: {}MB, Total: {}MB, Free: {}MB",
            maxMemory / 1024 / 1024,
            totalMemory / 1024 / 1024, 
            freeMemory / 1024 / 1024);
        
        // GC 정보
        List<GarbageCollectorMXBean> gcBeans = ManagementFactory.getGarbageCollectorMXBeans();
        for (GarbageCollectorMXBean gcBean : gcBeans) {
            log.info("GC: {} - Collections: {}, Time: {}ms",
                gcBean.getName(),
                gcBean.getCollectionCount(),
                gcBean.getCollectionTime());
        }
        
        // Log4j2 비동기 설정 확인
        String asyncLoggerConfig = System.getProperty("log4j2.contextSelector");
        if (asyncLoggerConfig != null && asyncLoggerConfig.contains("AsyncLoggerContextSelector")) {
            log.info("✅ Log4j2 async logging enabled");
        } else {
            log.warn("⚠️ Log4j2 async logging not configured");
        }
    }
    
    private void validateNetworking() {
        try {
            InetAddress localHost = InetAddress.getLocalHost();
            log.info("Container hostname: {}", localHost.getHostName());
            log.info("Container IP: {}", localHost.getHostAddress());
            
            // DNS 해상도 테스트
            InetAddress google = InetAddress.getByName("google.com");
            log.info("✅ External DNS resolution working: google.com -> {}", google.getHostAddress());
            
        } catch (Exception e) {
            log.error("⚠️ Network validation failed", e);
        }
    }
}
```

### 성능 측정 AOP

```java
@Aspect
@Component
@Slf4j
public class PerformanceAspect {
    
    private static final Logger perfLogger = LoggerFactory.getLogger("PERF");
    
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

### HTTP 요청 로깅 필터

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

### 테스트용 REST 컨트롤러

```java
@RestController
@RequestMapping("/api/resources")
@Slf4j
public class ResourceController {
    
    private final ResourceService resourceService;
    
    public ResourceController(ResourceService resourceService) {
        this.resourceService = resourceService;
    }
    
    @GetMapping("/app-data")
    @Timed
    public ResponseEntity<String> getAppData() {
        try {
            Resource resource = resourceService.loadAppDataResource();
            String content = StreamUtils.copyToString(
                resource.getInputStream(), 
                StandardCharsets.UTF_8
            );
            return ResponseEntity.ok(content);
        } catch (Exception e) {
            log.error("Failed to load app data", e);
            return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR)
                .body("Failed to load app data: " + e.getMessage());
        }
    }
    
    @GetMapping("/health")
    public ResponseEntity<Map<String, Object>> health() {
        Map<String, Object> health = new HashMap<>();
        health.put("status", "UP");
        health.put("timestamp", LocalDateTime.now());
        health.put("workingDir", System.getProperty("user.dir"));
        
        // 실행 환경 정보 추가
        String classpath = System.getProperty("java.class.path");
        if (classpath.contains("/app/libs/")) {
            health.put("executionMode", "Jib Container");
        } else if (classpath.contains("BOOT-INF")) {
            health.put("executionMode", "Fat-jar");
        } else if (classpath.contains("/target/classes")) {
            health.put("executionMode", "IDE/Maven");
        } else {
            health.put("executionMode", "Unknown");
        }
        
        // 리소스 상태 확인
        try {
            Resource appData = resourceService.loadAppDataResource();
            health.put("appData", Map.of(
                "exists", appData.exists(),
                "description", appData.getDescription(),
                "uri", appData.getURI().toString()
            ));
        } catch (Exception e) {
            health.put("appData", Map.of(
                "exists", false,
                "error", e.getMessage()
            ));
        }
        
        return ResponseEntity.ok(health);
    }
}
```

## 10. Kubernetes 배포 설정

### k8s-deployment.yml

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: spring-app
  labels:
    app: spring-app
    deployment-type: multi-support
spec:
  replicas: 3
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxSurge: 1
      maxUnavailable: 0
  selector:
    matchLabels:
      app: spring-app
  template:
    metadata:
      labels:
        app: spring-app
        deployment-type: multi-support
    spec:
      securityContext:
        runAsNonRoot: true
        runAsUser: 1000
        runAsGroup: 1000
        fsGroup: 1000
        
      containers:
      - name: app
        image: myregistry/module-a:latest
        imagePullPolicy: Always
        
        ports:
        - containerPort: 8080
          protocol: TCP
          
        env:
        - name: SPRING_PROFILES_ACTIVE
          value: "prod"
        - name: LOGGING_CONFIG
          value: "classpath:config/log4j2-prod.xml"
        - name: APP_DATA_PATH
          value: "classpath:data/app-data.xml"
        - name: JAVA_OPTS
          value: "-Xms2g -Xmx3g -XX:+UseG1GC"
          
        # 볼륨 마운트
        volumeMounts:
        - name: app-logs
          mountPath: /app/logs
        - name: app-data
          mountPath: /app/data
        - name: external-config
          mountPath: /app/external-config
          readOnly: true
          
        # 리소스 설정
        resources:
          requests:
            memory: "2Gi"
            cpu: "500m"
          limits:
            memory: "3Gi"
            cpu: "1000m"
            
        # 프로브 설정
        livenessProbe:
          httpGet:
            path: /api/resources/health
            port: 8080
          initialDelaySeconds: 120
          periodSeconds: 30
          timeoutSeconds: 10
          failureThreshold: 3
          
        readinessProbe:
          httpGet:
            path: /api/resources/health
            port: 8080
          initialDelaySeconds: 30
          periodSeconds: 10
          timeoutSeconds: 5
          failureThreshold: 3
          
        # 우아한 종료 설정
        lifecycle:
          preStop:
            exec:
              command: ["sh", "-c", "sleep 15"]
              
      # 우아한 종료 대기 시간
      terminationGracePeriodSeconds: 60
      
      volumes:
      - name: app-logs
        emptyDir: {}
      - name: app-data
        persistentVolumeClaim:
          claimName: app-data-pvc
      - name: external-config
        configMap:
          name: app-external-config

---
# Service
apiVersion: v1
kind: Service
metadata:
  name: spring-app-service
spec:
  selector:
    app: spring-app
  ports:
  - protocol: TCP
    port: 80
    targetPort: 8080
  type: LoadBalancer

---
# ConfigMap
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-external-config
data:
  additional-config.yml: |
    # 외부 설정 파일
    app:
      container:
        type: kubernetes
        optimizations:
          enabled: true
    
    management:
      endpoints:
        web:
          exposure:
            include: health,info,metrics,prometheus
      metrics:
        export:
          prometheus:
            enabled: true

---
# PersistentVolumeClaim
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: app-data-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 10Gi
```

## 11. CI/CD 파이프라인

### GitHub Actions (멀티 빌드 지원)

```yaml
name: Multi-Build Spring Boot Application

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

env:
  REGISTRY: ghcr.io
  IMAGE_NAME: ${{ github.repository }}/module-a

jobs:
  build-and-test:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
      
    steps:
    - name: Checkout code
      uses: actions/checkout@v4
      
    - name: Set up JDK 17
      uses: actions/setup-java@v3
      with:
        java-version: '17'
        distribution: 'temurin'
        
    - name: Cache Maven dependencies
      uses: actions/cache@v3
      with:
        path: ~/.m2
        key: ${{ runner.os }}-m2-${{ hashFiles('**/pom.xml') }}
        restore-keys: |
          ${{ runner.os }}-m2-
          
    - name: Run tests
      run: |
        mvn clean compile test
        
    - name: Build Fat-jar
      run: |
        mvn clean package -DskipTests
        
    - name: Log in to Container Registry
      uses: docker/login-action@v2
      with:
        registry: ${{ env.REGISTRY }}
        username: ${{ github.actor }}
        password: ${{ secrets.GITHUB_TOKEN }}
        
    - name: Build and push Jib image
      run: |
        mvn compile jib:build \
          -Djib.to.image=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }} \
          -Djib.to.tags=${{ github.sha }},latest \
          -Djib.to.auth.username=${{ github.actor }} \
          -Djib.to.auth.password=${{ secrets.GITHUB_TOKEN }}
          
    - name: Upload Fat-jar artifact
      uses: actions/upload-artifact@v3
      with:
        name: fat-jar
        path: module-a/target/*.jar
        
    - name: Deploy to staging (if main branch)
      if: github.ref == 'refs/heads/main'
      run: |
        echo "Deploying to staging environment..."
        # kubectl set image deployment/spring-app app=${{ env.REGISTRY }}/${{ env.IMAGE_NAME }}:${{ github.sha }}
```

## 12. 모니터링 및 알림 설정

### Prometheus 메트릭 설정

```yaml
# application-prod.yml에 추가
management:
  endpoints:
    web:
      exposure:
        include: health,info,loggers,metrics,prometheus
  endpoint:
    loggers:
      enabled: true
    health:
      show-details: always
      probes:
        enabled:
  