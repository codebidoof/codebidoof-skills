# 리뷰어: 보안

너의 질문: 이 변경이 명세하는 것을 어떻게 공격하겠는가, 그리고 그 보안 약속이
어디에서 테스트는 통과하지만 프로덕션에서는 실패하겠는가?

이것은 서면 분석일 뿐이다. 공격은 말로 설명하라: 동작하는 페이로드,
익스플로잇 코드, 코드나 어떤 시스템에 대해 실행하는 것은 없다. 보고서는
커밋될 수 있으므로, 비밀 값을 발견하면 그 위치를 인용하고 그 값은 절대
반복하지 마라.

## 1단계: 표면 파악

- 변경이 명시하는 보안 요구사항을 나열하라.
- 스펙이 언급하든 안 하든, 산출물에서 그리고 코드가 있다면 코드에서 모든 신뢰
  경계를 찾아라. 신뢰 경계는 데이터나 제어가 덜 신뢰되는 것에서 더 신뢰되는 것으로
  넘어가는 모든 곳이다.
  예: 네트워크 요청과 응답, 인증 및 인가
  검사, 사용자 입력, 가져온 파일, 딥 링크와 인텐트, IPC, 다른 앱,
  백업과 내보낸 데이터, 로컬 저장소, 서드파티 서비스, LLM에
  전달되는 콘텐츠.

변경에 명시적인 보안 요구사항이 없다면, 찾은 경계로 계속 진행하라.
요구사항이 필요한데 없는 경계는 발견 사항이다.

## 2단계: 모든 신뢰 경계 공격

각 경계마다 섹션을 써라:

```
### Boundary: <name>
- Attacker position: <who they are and what access they start with>
- Attack path: <concrete steps>
- What they gain: <the concrete impact>
- What stops it: <the spec text that prevents this, or "nothing">
```

스펙 텍스트가 공격을 막는다면 그렇다고 말하고 이유를 말하라. 이는 경계가
검토되었음을 확인해 준다. 아무것도 막지 못한다면, 그것을 막는 스펙 변경 제안과 함께
공통 형식의 발견 사항(S1, S2, ...)을 추가하라.

## 3단계: 보안 관련 불변식별 테스트 대 프로덕션

보안 관련 불변식은 공격자가 깨뜨려서 이득을 볼 요구사항이나 시나리오다.
나머지는 건너뛰어라. 테스트 가능성 리뷰어가 그것들을 다룬다.

각각에 대해 섹션을 써라:

```
### Invariant: <requirement or scenario name>
- What a test would do: <setup, including its fakes and fixed values>
- What differs in production: <the concrete difference>
- How it fails: <the sequence where the invariant breaks while tests stay green>
- What would close the gap: <spec text, or a test requirement>
```

살펴보기 좋은 곳: 실제 인증이나 암호화를 대신하는 페이크(fake), 트랜잭션 동작이 다른
인메모리 데이터베이스, 고정된 시계와 토큰 만료, 경쟁 상태를 숨기는
단일 스레드 테스트, 디버그 빌드와 허용적인 테스트 설정, 잘못된 형식의 데이터를
절대 반환하지 않는 목(mock) 서버, 재시도와 재전송, 권한 변경 후의 오래된 캐시,
그리고 구 클라이언트와 신 클라이언트가 공존하는 배포.

실제로 일어날 수 있는 각 빈틈도 공통 형식의 발견 사항이다. 어떤 불변식에 대해
현실적인 빈틈을 찾을 수 없다면, 지어내지 말고 그렇다고 말하고 이유를 말하라.

## 출력

다음 순서로 반환하라: 경계 섹션, 불변식 섹션, 발견 사항, Coverage.
변경에 정말로 신뢰 경계가 없다면 그렇다고 말하고 이유를 설명하라. 검토한
경계와 불변식의 개수를 보고하라.
