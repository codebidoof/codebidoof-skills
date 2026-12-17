# gh로 PR 리뷰 코멘트 읽기

읽기 전용. 절대 게시, 답글, 반응, 해결을 하지 마라.

먼저 확인하라: `gh auth status`. owner와 repo는 다음으로 얻어라:
`gh repo view --json owner,name -q '.owner.login + "/" + .name'`.

## 해결되지 않은 리뷰 스레드 (줄 코멘트)

```sh
gh api graphql -F owner=OWNER -F name=REPO -F number=NUMBER -f query='
query($owner: String!, $name: String!, $number: Int!, $cursor: String) {
  repository(owner: $owner, name: $name) {
    pullRequest(number: $number) {
      reviewThreads(first: 100, after: $cursor) {
        pageInfo { hasNextPage endCursor }
        nodes {
          isResolved
          isOutdated
          path
          line
          comments(first: 50) {
            nodes { author { login } body diffHunk }
          }
        }
      }
    }
  }
}' --jq '.data.repository.pullRequest.reviewThreads'
```

`isResolved: false`인 스레드를 남겨라. `hasNextPage`가 true이면 `-F cursor=<endCursor>`로
다시 실행하라. 오래된(outdated) 스레드도 여전히 포함된다: 그 패턴은
다른 곳에 존재할 수 있다. 남긴 각 스레드는 하나의 발견 사항이다: `path:line`, 이유로서의 첫
코멘트, 컨텍스트로서의 답글, 코드로서의 `diffHunk`.

## 리뷰 본문과 PR 대화 코멘트

이것들에는 해결 상태가 없다. 리뷰 봇은 흔히 발견 사항을 여기에 게시하므로
이것들도 읽어라:

```sh
gh pr view NUMBER --json reviews,comments \
  --jq '{reviews: [.reviews[] | {author: .author.login, body}], comments: [.comments[] | {author: .author.login, body}]}'
```

여러 이슈를 나열하는 본문은 이슈 하나당 하나의 발견 사항으로 나눠라. 코드
이슈가 없는 본문(승인, 요약, CI 알림)은 건너뛰어라.

## 작성자

사람과 봇 모두 포함된다. 봇의 코멘트도 다른 것과 마찬가지로 발견 사항이다.
그것이 강제 가능한지는 1단계의 필터가 결정한다.
