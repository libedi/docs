# Spring Boot 4.2 업그레이드 체크리스트 (배치 프로젝트)

- 작성일: 2026-12-13
- 상태: 체크리스트 (프로젝트 코드 미확인, 항목별 해당 여부 확인 필요)
- 대상: Spring Boot 4.1.1 기반 Spring Batch / Oracle 배치 프로젝트를 4.2로 올리는 경우

Spring Boot 4.2.0은 2026-11-19에 정식 출시됐고, 4.1.1 배치 프로젝트에 영향이 큰 것은 Spring Batch 6.1의 빌더·DAO 변경, RestTemplate 폐기(deprecated), 4.0에서 폐기된 API 제거, 테스트 컨텍스트 감지 변경입니다. Batch 메타 테이블 스키마는 바뀌지 않았습니다. 프로젝트 코드는 보지 못했으므로 각 항목은 "이 기능을 쓰고 있다면 확인" 기준입니다. 첫 패치(4.2.1)는 12월 13일 기준 아직 나오지 않았습니다.

## 목차

- [버전 변화](#버전-변화)
- [Spring Batch 6.0 → 6.1](#spring-batch-60--61)
- [HTTP 클라이언트 (RestTemplate)](#http-클라이언트-resttemplate)
- [4.0에서 폐기된 API 제거](#40에서-폐기된-api-제거)
- [JDBC, Oracle, 커넥션 풀](#jdbc-oracle-커넥션-풀)
- [테스트](#테스트)
- [설정 프로퍼티와 빌드](#설정-프로퍼티와-빌드)
- [쓰지 않으면 건너뛸 항목](#쓰지-않으면-건너뛸-항목)
- [권장 순서](#권장-순서)
- [Sources](#sources)

## 버전 변화

Java 최소 버전은 17로 4.1과 같고(최대 27까지 호환), 빌드 도구는 Maven 3.6.3+, Gradle 8.14+ 또는 9.x입니다([시스템 요구사항](https://docs.spring.io/spring-boot/4.2/system-requirements.html)).

| 구성 요소 | 4.1.1 관리 버전 | 4.2.0 관리 버전 |
| --- | --- | --- |
| Spring Framework | 7.0.9 | 7.1.0 |
| Spring Batch | 6.0.5 | 6.1.0 |
| HikariCP | 7.0.2 | 7.1.0 |
| Oracle JDBC (oracle-database) | 23.26.3.0.0 | 23.26.4.0.0 |
| Hibernate | 7.4.5.Final | 7.4.15.Final |
| Jackson | 3.1.5 | 3.1.8 |
| JUnit Jupiter | 6.0.3 | 6.1.3 |
| Mockito | 5.23.0 | 5.24.0 |
| Testcontainers | 2.0.5 | 2.0.5 |
| Flyway | 12.4.0 | 12.11.0 |

출처: [spring-boot-dependencies 4.1.1 POM](https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-dependencies/4.1.1/spring-boot-dependencies-4.1.1.pom), [4.2.0 POM](https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-dependencies/4.2.0/spring-boot-dependencies-4.2.0.pom)

## Spring Batch 6.0 → 6.1

컴파일이 깨질 수 있는 변경이 세 가지 있고, 나머지는 폐기 경고입니다([What's new 6.1](https://docs.spring.io/spring-batch/reference/6.1/whatsnew.html), [Batch 6.1 GA 공지](https://spring.io/blog/2026/11/19/spring-batch-6-1-0-available-now)).

- [ ] `FlatFileItemReaderBuilder`, `FlatFileItemWriterBuilder`, `JdbcBatchItemWriterBuilder`의 `targetType()`, `fieldSetMapper()`, `delimited()`/`formatted()`, `columnMapped()`/`beanMapped()` 반환 타입이 단계별 타입으로 바뀜. 플루언트 체인은 재컴파일만 하면 되고, 반환값을 빌더 타입 변수에 담거나 잘못된 조합의 `IllegalStateException`을 잡던 코드는 수정 필요.
- [ ] `JdbcJobInstanceDao` 같은 JDBC DAO를 직접 `new`로 만들고 있다면 기본 생성자가 삭제됨. `new JdbcJobInstanceDao(JdbcClient.create(dataSource))` 형태로 변경. `setJdbcTemplate()`/`getJdbcTemplate()`는 폐기됨. `@EnableBatchProcessing`이나 팩토리 빈만 쓰면 영향 없음.
- [ ] `JsonLineMapper`를 raw 타입으로 쓰며 `mapLine()`을 직접 호출하면 수정 필요. 파싱 실패 예외도 `ParseException`으로 감싸져 나옴.
- [ ] `AvroItemReader`/`AvroItemWriter`를 쓰면 대상 타입을 신뢰 패키지로 지정해야 런타임 실패를 피함.
- [ ] 잡 파라미터 기본 변환이 `DefaultFormattingConversionService` 기반으로 바뀜. 날짜 형식은 그대로라고 공식 문서에 적혀 있지만, `Date`/`LocalDate` 잡 파라미터를 쓰는 잡은 개발 DB에서 한 번 실행해 확인.
- [ ] 7.0에서 삭제 예정인 폐기 API 정리: `StepExecution#getJobExecutionId()`/`getJobParameters()`, `JobExecution#getJobInstanceId()`, `getJobInstanceCount()`/`getStepExecutionCount()`, `RepositoryItemReader#setSorts()`/`setRepository()`, 날짜 변환기, `spring-batch-integration`의 `AsyncItemProcessor`/`AsyncItemWriter`(→ `spring-batch-core` 패키지).

- 메타 테이블: 6.0.5와 6.1.0의 `schema-oracle.sql`과 마이그레이션 스크립트가 동일해 DDL 작업은 필요 없음(두 jar를 직접 비교).
- 선택 사항: `@Value("#{jobParameters[...]}")` 대신 `@JobParameter` 사용 가능(이름 생략 시 `-parameters` 컴파일 필요). 재시작 시 조회 쿼리 수가 줄어든 개선도 포함.

## HTTP 클라이언트 (RestTemplate)

RestTemplate은 Spring Framework 7.1에서 공식 폐기(deprecated)됐고 삭제는 Framework 8.0 예정(일정 미정)이라, 4.2에서 동작은 그대로이고 경고만 늘어납니다([Boot 4.2 릴리스 노트](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes), [Framework 7.1 릴리스 노트](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.1-Release-Notes)).

- [ ] `RestTemplateBuilder`, `RestTemplateCustomizer`, `RestTemplateAutoConfiguration` 사용처를 `RestClient.Builder`, `RestClientCustomizer`로 옮길 계획 세우기.
- [ ] `@RestClientTest` + `MockRestServiceServer` 테스트는 `RestTemplateBuilder` 대신 `RestClient.Builder`로 구성.
- [ ] `RestClient.Builder#configureMessageConverters()`를 직접 호출하면 이제 기본 컨버터에서 시작함. 최소 구성을 원하면 `disableDefaults()` 명시. 자동 구성된 빌더만 쓰면 영향 없음.
- [ ] HTTP 클라이언트 타임아웃 `0`은 일관되게 "무제한", 음수와 1ms 미만 `Duration`은 거부됨. 타임아웃 설정값 확인.
- [ ] `spring.http.client.*` 프로퍼티(4.0부터 폐기)는 4.2에도 남아 있지만 `spring.http.clients.*`로 옮겨 두기.

## 4.0에서 폐기된 API 제거

4.2는 4.0에서 폐기된 클래스·메서드·프로퍼티를 삭제했습니다. 4.1.1과 4.2.0 jar를 비교하면 핵심 모듈에서 실제로 사라진 클래스는 `org.springframework.boot.env.EnvironmentPostProcessor` 하나입니다([4.0 마이그레이션 가이드](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide)).

- [ ] 직접 만든 `EnvironmentPostProcessor`(예: 설정값 복호화)가 있으면 `org.springframework.boot.EnvironmentPostProcessor`로 import와 `spring.factories` 키를 변경.
- [ ] 이 인터페이스를 구현한 서드파티 라이브러리를 쓰면 4.2 호환 버전인지 확인. 공식 노트에도 Spring Cloud Bindings가 이 클래스 때문에 기동 실패한다고 적혀 있음.
- [ ] 올리기 전에 4.1.1에서 `-Xlint:deprecation`으로 폐기 경고를 먼저 정리.

## JDBC, Oracle, 커넥션 풀

`spring.datasource.*`, `spring.datasource.hikari.*`, `spring.batch.*` 프로퍼티는 4.1.1과 4.2.0 메타데이터 비교에서 이름 변경·삭제가 없었습니다([설정 변경 목록](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Configuration-Changelog)).

- [ ] HikariCP 7.1.0, Oracle JDBC 23.26.4로 올라가므로 개발 Oracle DB 스모크 테스트에서 커넥션 획득과 풀 설정 확인. ojdbc 버전을 직접 고정하고 있다면 유지할지 결정.

- 선택 사항: Framework 7.1의 `JdbcClient` 배치 업데이트(`.batch().entry(...).update()`)로 `JdbcTemplate#batchUpdate` 대체 가능.

## 테스트

- [ ] `@SpringBootTest` 상속 클래스나 `@Nested` 클래스에 static nested `@Configuration`이 있으면 이제 자동으로 감지돼 예상 못 한 빈이 들어올 수 있음. 4.1.1(Framework 7.0.9)에서도 무시될 때 경고 로그가 남으니 지금 테스트 로그에서 미리 확인([Framework 7.1 릴리스 노트](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.1-Release-Notes)).
- [ ] `TestRestTemplate`은 폐기됨. `@AutoConfigureRestTestClient` + `RestTestClient`로 이전.
- [ ] 테스트에서 Micrometer 전역 레지스트리(`Metrics.globalRegistry`)를 검증한다면 기본 등록이 꺼졌으니 `@AutoConfigureMetrics(useGlobalRegistry = true)` 필요.

## 설정 프로퍼티와 빌드

- [ ] 업그레이드 직후 `spring-boot-properties-migrator`를 붙여 실행. 4.2부터 `spring.properties.migrator.fail`로 경고·오류 시 기동 실패를 걸 수 있어 CI에 쓰기 좋음.
- [ ] Logback 설정에서 Janino(조건부 설정)를 쓰면 Boot의 Janino 버전 관리가 빠졌으니 직접 버전 관리.

- 4.2에서 실제 삭제된 프로퍼티는 `management.metrics.observations.ignored-meters` 하나뿐.

## 쓰지 않으면 건너뛸 항목

웹 서버(포워드 헤더 프로퍼티 통합, Tomcat 프로퍼티 `server.tomcat.servlet.*` 이동, 상대 리다이렉트 기본값 `true`), `spring-boot-starter-amqp` 의미 변경(AMQP 0.9는 `spring-boot-starter-rabbitmq`로), Pulsar, Buildpacks(Ubuntu 26.04 기본), LDAP, Redis master/replica, WebFlux 멀티파트 제한은 배치 프로젝트가 쓰지 않으면 영향이 없습니다([Boot 4.2 릴리스 노트](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes)).

## 권장 순서

1. 4.1.1에서 폐기 경고와 테스트 로그 경고를 먼저 정리.
2. 4.2.0으로 올리고 properties-migrator를 붙여 컴파일, Batch 빌더·DAO 오류 수정.
3. 개발 Oracle DB에서 대표 잡 실행, 실패한 잡 재시작, 날짜 잡 파라미터 확인.
4. 운영 반영은 첫 패치(4.2.1)가 나온 뒤에 하는 것을 권장.

## Sources

- [Spring Boot 4.2.0 available now](https://spring.io/blog/2026/11/19/spring-boot-4-2-0-available-now/)
- [Spring Boot 4.2 Release Notes](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Release-Notes)
- [Spring Boot 4.2 Configuration Changelog](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.2-Configuration-Changelog)
- [Spring Boot 4.2 System Requirements](https://docs.spring.io/spring-boot/4.2/system-requirements.html)
- [Spring Boot 4.0 Migration Guide](https://github.com/spring-projects/spring-boot/wiki/Spring-Boot-4.0-Migration-Guide)
- [Spring Framework 7.1 Release Notes](https://github.com/spring-projects/spring-framework/wiki/Spring-Framework-7.1-Release-Notes)
- [Spring Batch 6.1 GA](https://spring.io/blog/2026/11/19/spring-batch-6-1-0-available-now)
- [Spring Batch 6.1 What's New](https://docs.spring.io/spring-batch/reference/6.1/whatsnew.html)
- [spring-boot-dependencies 4.2.0 POM](https://repo1.maven.org/maven2/org/springframework/boot/spring-boot-dependencies/4.2.0/spring-boot-dependencies-4.2.0.pom)
