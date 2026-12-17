# /never-again을 위한 PRISM

PRISM은 에이전트의 edit, turn, commit, push 시점에 저장소 자체의 명령을 실행하는
검증 프레임워크다. 자체 규칙은 제공하지 않는다: 저장소가 설정한
도구가 무엇이든 그것을 강제한다. 그러므로 PRISM이 이미 실행하는 도구에 추가된
새 규칙은 PRISM 변경 없이 강제된다.

저장소의 `.prism/CONFIG.md`가 그 버전의 전체 키 레퍼런스다. 단계를 추가하거나
변경할 때 읽어라. 아래 내용은 이 스킬에 필요한 부분이다.

## 무엇이 어디에 있는가

- `.prism/prism.yml`: 게이트별 단계. 보호됨: 편집하면 사용자에게 묻는다.
- `./prism config show`: 설정이 어떻게 해석되는지. `./prism config check`:
  설정을 검증한다.
- `./prism status`: 무엇이 차단하는지, 무엇이 억제되었는지, baseline.
- `./prism doctor`: 설치를 확인하고 각 단계의 `proof`를 심는다.
- `./prism run edit|turn|commit|push`: 게이트의 단계를 지금 실행한다.

## 게이트 선택

| 게이트 | 시점 | 시간 제한 | 적합한 용도 |
|---|---|---|---|
| `edit` | 각 파일 편집 후, 그 파일에 대해 | 60 s | 빠른 CLI가 있는 단일 파일 포매터와 린터; `fix`가 있는 유일한 게이트 |
| `turn` | 에이전트가 턴을 끝내기 전 | 30 min | 변경된 모듈이나 저장소에 대한 빠른 검사: lint, 아키텍처 테스트, 중복 |
| `commit` | 에이전트의 `git commit` 전, 커밋할 내용에 대해 | 10 min | 모든 커밋에서 성립해야 하는 검사; 빠르게 유지하라 |
| `push` | 에이전트의 `git push` 전 | 60 min | 비싼 검사: 기기 테스트, 커버리지 하한 |

검사는 안정적으로 실행될 수 있는 가장 저렴한 게이트에 두어라. 매우 비싼
검사(뮤테이션 테스트)는 보통 PRISM이 아니라 CI에 속한다.

참고:
- 서브에이전트 게이트는 `gates.turn`의 모듈별 단계(`{module}`,
  `{modules}`, `{modules:<task>}` 또는 `{path}`를 사용하는 것)만 실행한다.
  저장소 전체 단계는 서브에이전트에 대해 실행되지 않는다.
- 플레이스홀더: `{file}` (edit 전용), `{module}`, `{modules}`,
  `{modules:<task>}`, `{path}`. `files:`는 단계를 일치하는 변경으로 한정한다.

## 단계

```yaml
gates:
  turn:
    - name: detekt
      run: ./gradlew {modules:detekt}
      files: "**/*.kt"
      baseline: {record: ./gradlew detektBaseline, files: "**/detekt-baseline.xml"}
      proof: {file: core/domain/src/commonMain/kotlin/PrismProof.kt,
              content: 'fun proof() = runCatching { 1 }', expect: ForbiddenMethodCall,
              clean: 'fun proof() = 1'}
```

- `proof`: doctor가 심는 나쁜 스니펫, 출력이 반드시 포함해야 하는 텍스트,
  그리고 선택적으로 통과해야 하는 깨끗한 스니펫. 네가 만드는 모든 단계에
  하나씩 추가하라. 기존 단계에 새 규칙을 추가하는 경우, 그 단계에 proof가 없다면
  proof가 새 규칙을 가리키도록 하는 것을 고려하라.
- `posture`: `observe`는 보고만, `enforce`는 차단(기본값).
  /never-again 규칙은 즉시 강제된다: 이에 대해 `observe`를 **절대** 추가하지 마라.

## Baseline

단계의 `baseline`은 오늘의 발견 사항을 도구 자체의 baseline 파일에 기록해,
그것들은 더 이상 차단하지 않고 새로운 것들은 여전히 실패하게 한다. `./prism baseline`은
baseline 파일이 하나라도 존재하면 실행을 거부하므로, 새 단계의 baseline은
그 단계 자체의 `record` 명령으로 기록하라. `./prism baseline count|group|list`는
무엇이 남았는지 보여 준다. 그것을 줄여 나가는 것은 별개의 작업이다.
