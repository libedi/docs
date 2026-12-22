# DB MCP 서버의 Spring AI 2.1.1 업그레이드와 Kiro 호환성 검토

- 작성일: 2026-12-22
- 상태: 사내 환경 검증용 초안 v1.0
- 대상: Spring AI 2.0.1 기반 DB MCP 서버와 Kiro IDE·CLI
- 범위: 서버 의존성 업데이트, 전송 방식별 영향, MCP 2026-07-28 호환성 검증

## 1. 권고안

Spring Boot 4.2.1과 Spring AI 2.1.1을 함께 적용하고 현재 MCP 통신 설정을 유지한다. 기존 도구의 동작을 확인한 뒤 별도 테스트 설정에서만 `MODERN`을 켠다. 두 변경을 분리하면 도구가 사라졌을 때 서버 업그레이드와 프로토콜 전환 중 어느 단계에서 문제가 생겼는지 알 수 있다.

Boot 4.2 전환이 어렵다면 4.1 계열에서 Spring AI 2.0.4를 우선 검토한다. 12월 18일 공개된 두 MCP 보안 수정은 양쪽에 모두 포함됐다.

| 선택지 | 공식 빌드 기준 | MCP Java SDK | 적용 목적 |
| --- | --- | --- | --- |
| Spring AI 2.0.4 | Boot 4.1.4 | 2.1.1 | 4.1 계열 유지 및 보안 패치 |
| Spring AI 2.1.1 | Boot 4.2.1 | 2.2.1 | 보안 패치와 신규 MCP 규격 지원 |

## 2. DB MCP 서버에 미치는 영향

| 적용 대상 | 변경 사항 | 확인할 내용 |
| --- | --- | --- |
| 세션 기반 Streamable HTTP Starter | 최대 세션 수와 유휴 만료 설정 추가 | 클라이언트 강제 종료 후 정리, 만료 후 재연결 |
| WebMVC MCP 엔드포인트 | 과대 요청 본문으로 인한 힙 고갈 취약점 수정 | 정상 SQL 요청과 큰 요청의 처리 결과 |
| 애노테이션 기반 서버 | Bean 생성 순서에 따른 메서드 등록 문제 수정 | 재시작 전후 도구 이름과 입력 스키마 비교 |
| 서버 설정을 직접 확장한 경우 | 공통 `McpServerCustomizer` 제공 | 기존 Builder 커스터마이징과 직접 참조한 SDK API의 컴파일 확인 |
| 신규 규격을 사용하는 서버 | 추가 입력 요청, 진행 알림, 도구 변경 구독 지원 | 사용하는 기능별로 클라이언트 지원 확인 |

세션 기반 Streamable HTTP의 수정 버전 기본값은 다음과 같다. 기본값을 그대로 쓰면 설정을 추가할 필요가 없다.

```yaml
spring:
  ai:
    mcp:
      server:
        streamable-http:
          max-sessions: 10000
          session-idle-timeout: 30m
```

유휴 만료를 `0`으로 설정하면 자동 정리가 꺼진다. STDIO 전용 서버에는 위 HTTP 설정과 WebMVC 요청 본문 패치가 직접 적용되지 않는다.

MCP 세션 수와 JDBC 커넥션 풀 크기는 독립적이다. HTTP 요청 크기 제한도 조회 결과의 크기를 제한하지 않는다. 기존 최대 조회 건수, 응답 크기, LOB 처리, SQL 타임아웃과 읽기 전용 권한을 별도로 검증한다. SQL 실행 속도나 VDI 메모리 사용량이 개선된다는 전제는 두지 않는다.

## 3. Kiro의 MODERN 지원 여부

`MODERN`은 Spring AI에서 MCP 2026-07-28 규격을 선택하는 설정이다. 기존 `STATELESS`와 구분한다. 새 규격에서는 초기 `initialize` 협상과 서버 세션 없이 요청마다 버전과 클라이언트 기능을 전달한다. 일반적인 `@McpTool` 메서드는 재사용할 수 있다. 세션에 조회 상태나 사용자 정보를 저장하는 코드는 별도 점검한다.

| 클라이언트 | 공개 근거 | 판단 |
| --- | --- | --- |
| Kiro IDE | 공식 문서에 STDIO와 HTTP/SSE 지원 명시 | 2026-07-28 규격 지원 여부 미확인 |
| Kiro CLI 3.5.0 Windows STDIO | 이슈 #12539에서 2026-07-28로 `server/discover` 전송 후 도구 목록 조회 실패 보고 | 신규 규격 탐색 동작 확인 |
| Kiro CLI 3.7.1 Windows STDIO | 같은 제보자가 AWS 프록시에서 목록 조회와 호출 성공 보고 | 실제 호출 규격과 Spring AI 서버 호환성은 추가 확인 필요 |
| Kiro CLI HTTP | 공식 문서에 원격 연결 지원 명시 | STDIO 사례로 HTTP 호환성을 판정할 수 없음 |

공식 문서의 전송 방식 지원과 MCP 규격 버전 지원은 별개다. CLI 이슈는 공개 미러에서 확인한 사용자 보고다. 탐색용 프로세스와 실제 호출 프로세스가 다를 수 있으므로 첫 프로세스 종료만으로 실패를 판단하지 않는다.

## 4. 사내 에이전트 검증 절차

1. 현재 Boot·Spring AI·MCP SDK 버전, Starter, 활성 프로파일, 전송 방식, Kiro IDE·CLI 버전을 기록한다. 사내 Nexus에서 대상 의존성이 해석되는지 확인한다.
2. 변경 전 IDE와 CLI 각각에서 도구 목록과 입력 스키마를 저장한다. 테스트 테이블의 컬럼 조회, 결과가 없는 조회, 잘못된 테이블명에 대한 응답을 기록한다.
3. Boot와 Spring AI BOM을 변경한다. SDK 직접 지정 및 버전 충돌을 확인하고 기존 빌드와 테스트를 실행한다. 기존 통신 설정에서 2단계를 반복한다.
4. 별도 테스트 서버에만 아래 설정을 적용한다. STDIO는 별도 실행 설정을, HTTP는 별도 포트를 사용한다.

```properties
spring.ai.mcp.server.protocol=MODERN
```

5. IDE와 CLI를 각각 재연결한다. 서버에서 실제 `tools/list`와 `tools/call`의 요청 메타데이터 중 `io.modelcontextprotocol/protocolVersion`이 `2026-07-28`인지 확인한다. SQL, 응답 본문, 인증 정보는 기록하지 않는다. STDIO 로그는 표준 오류로 보낸다.
6. 정상 조회와 오류 응답을 기존 결과와 대조하고 재시작 후 반복한다. 탐색만 성공하거나 실제 호출 버전을 확인하지 못하면 미확인으로 기록한다.

| 환경 | 버전 / 전송 방식 | 기존 설정 회귀 | 실제 호출 규격 | 목록 / 조회 / 오류 / 재연결 | 판정 |
| --- | --- | --- | --- | --- | --- |
| Kiro IDE | 미기록 | 미실행 | 미확인 | 미실행 | 보류 |
| Kiro CLI | 미기록 | 미실행 | 미확인 | 미실행 | 보류 |

공용 서버는 사용하는 모든 클라이언트가 통과한 뒤 전환한다. 신규 규격에서만 문제가 생기면 2.1.1을 유지하고 기존 통신 설정으로 복원한다. 기존 설정에서도 회귀가 발생하면 Boot 4.1과 Spring AI 2.0.4 조합을 검증한다.

## 5. 참고 자료

- [Spring AI 2.1 업그레이드 가이드](https://docs.spring.io/spring-ai/reference/upgrading/spring-ai-2-1.html)
- [Spring AI 2.1.0 신규 MCP 기능](https://spring.io/blog/2026/11/20/spring-ai-2-1-0-GA-available-now/)
- [Spring AI 2.1.1 및 2.0.4 릴리스](https://spring.io/blog/2026/12/18/spring-ai-2-1-1-and-2-0-4-available-now/)
- [CVE-2026-59490 세션 관리](https://spring.io/security/cve-2026-59490/)
- [CVE-2026-59493 WebMVC 요청 본문](https://spring.io/security/cve-2026-59493/)
- [Kiro 공식 MCP 지원 범위](https://kiro.dev/docs/mcp/)
- [Kiro 이슈 #12539](https://github.com/kirodotdev/Kiro/issues/12539) · [공개 미러](https://githubhelp.com/kirodotdev/Kiro/issues/12539)
