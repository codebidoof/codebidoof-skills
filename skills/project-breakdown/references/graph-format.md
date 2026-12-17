# graph.json 형식과 빌드 스크립트

`docs/breakdown/graph.json`은 청크와 간선의 단일 진실 공급원이다. 웨이브, 해제(unlocks), 크리티컬 패스, 파일 번호는 스크립트가 계산하며, 절대 손으로 쓰지 않는다.

```json
{
  "project": {
    "name": "Pulse",
    "summary": "Real-time team check-in app for Android, iOS and web."
  },
  "areas": [
    { "id": "contract", "name": "API Contract" },
    { "id": "backend",  "name": "Backend" },
    { "id": "mobile",   "name": "Mobile (KMP)" },
    { "id": "infra",    "name": "Infrastructure", "color": "#8b5cf6" }
  ],
  "chunks": [
    {
      "id": "be-scaffolding",
      "title": "Backend scaffolding & architecture",
      "area": "backend",
      "size": "M",
      "summary": "Project setup, module layout, DB + migrations tooling, CI config.",
      "doneWhen": "Service boots locally and in CI with a health endpoint and an empty migration.",
      "dependsOn": []
    }
  ]
}
```

필드:
- `areas[].color`는 선택이다. 뷰어는 나열된 순서대로 영역마다 구별되는 색을 할당한다.
- `chunks[].id`: 짧은 kebab-case, 도움이 되는 경우 플랫폼 접두사를 붙인다(`be-`, `android-`, `web-`, `kmp-`).
- `size`: `S`, `M` 또는 `L`.
- `summary`: 1–3문장, 뷰어의 사이드 패널에 표시된다.
- `doneWhen`: 한 문장, 사이드 패널에 표시된다.
- `dependsOn`: 강한 의존성의 id만.

## 스크립트

```
python3 <skill-dir>/scripts/build_graph.py docs/breakdown/graph.json [--check] [--out PATH]
```

- 검증: 고유한 id, 알려진 영역, 알려진 의존성 id, 유효한 크기, 순환 없음. 오류가 있으면 0이 아닌 코드로 종료한다.
- 경고: 중복된 전이 간선, 아무것에도 의존하지 않고 아무것도 해제하지 않는 청크, 단일 L 청크 병목이 있는 웨이브.
- 계산: 청크별 웨이브(1 + 의존성들의 최대 웨이브), 해제, 크기로 가중치를 준 크리티컬 패스(S=1, M=2, L=3), 그리고 `NN-<id>.md` 파일 순서(웨이브, 그다음 영역 순서, 그다음 id 순).
- `--check`가 없으면 `assets/graph-viewer.html`로부터 `graph.json` 옆에(또는 `--out`에) `graph.html`을 쓴다.
