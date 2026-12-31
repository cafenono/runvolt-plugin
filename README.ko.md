# Claude Code용 runvolt 플러그인

[English](README.md) | **한국어** | [日本語](README.ja.md)

[runvolt](https://runvolt.app)는 내 컴퓨터에서 job을 실행하는 CI 서비스입니다. 이 플러그인을 설치하면 Claude가 CI의 job을 실행하고, 실패한 이유를 읽고, job을 정의하는 `.runvolt.yml`을 작성합니다.

## 설치

```sh
claude plugin marketplace add cafenono/runvolt-plugin
claude plugin install runvolt@runvolt
```

Claude Code를 켜고 `/mcp`에서 `plugin:runvolt:runvolt`를 골라 로그인합니다. 브라우저에서 연결할 워크스페이스와 허용할 일(**결과와 로그 보기** 또는 **보기, 실행, 취소**)을 고릅니다. API 토큰을 만들거나 붙여 넣을 필요가 없고, 90일 동안 쓰지 않았을 때만 다시 로그인합니다.

runvolt 계정이 필요합니다. 없으면 [가입](https://console.runvolt.app/signup)하세요.

## 이렇게 말해 보세요

- "shop의 마지막 실행이 왜 실패했어?"
- "이 브랜치에서 test를 실행하고 끝나면 알려 줘."
- "실패한 e2e를 고쳐서 push하고 다시 실행해 줘."
- "오늘 main에서 새로 실패한 것을 고쳐서 PR을 올려 줘."
- "매일 새벽 3시에 E2E 테스트를 돌리는 job을 .runvolt.yml에 추가해 줘."

## 들어 있는 것

| 구성 | 하는 일 |
| --- | --- |
| `runvolt` MCP 서버 | `https://console.runvolt.app/mcp`에 연결합니다. |
| `run-ci` 스킬 | job을 실행하고, 끝날 때까지 기다리고, 실패한 원인을 찾는 방법 |
| `fix-ci` 스킬 | 새로 실패한 job을 찾아 코드로 고칠 수 있는 것을 고치고 PR을 올리는 방법 |
| `write-config` 스킬 | 서버가 주는 안내에 따라 `.runvolt.yml`에 job을 적는 방법 |

서버에는 도구가 12개 있습니다. job을 적는 안내는 서버의 스킬 `create-job`으로도 줍니다.

- **읽기만 하는 도구:** `list_projects`, `get_project`, `list_runs`, `list_failures`, `get_run`, `get_failure`, `search_logs`, `get_job_guide`, `validate_config`
- **무언가를 바꾸는 도구:** `trigger_run`, `retry_run`, `cancel_run`

job을 만들거나 고치는 도구는 없습니다. Claude는 저장소에 job을 적으므로 코드처럼 리뷰할 수 있습니다. 배포하는 job을 실행하면 실제로 배포합니다. Claude가 보기만 하게 하려면 로그인할 때 **결과와 로그 보기**를 고르세요.

## 실패한 CI를 정해진 간격으로 고치기

Claude Code나 Codex가 한 시간마다, 또는 하루에 한 번 새 실패를 확인하고 코드로 고칠 수 있는 것을 PR로 올리게 할 수 있습니다. [runvolt](https://console.runvolt.app)의 워크스페이스 설정에서 **실패한 CI 고치기**를 따라 하세요. 붙여 넣을 글이 있고, 예약 하나로 모든 프로젝트를 보거나 하나만 고를 수 있습니다. PR은 사람이 검토하고 병합하며, 확인할 때마다 자기 Claude나 Codex의 사용량을 씁니다.

## 어디로 무엇을 보내는지

- 플러그인에는 훅, 스크립트, 프로그램이 없습니다. 안내 파일 세 개와 서버 주소 하나만 더합니다.
- Claude가 도구를 쓰면 프로젝트와 job의 이름, 커밋 해시, 브랜치, 검색어, `.runvolt.yml`의 내용을 HTTPS로 `console.runvolt.app`에 보냅니다. 소스 코드와 대화 내용은 보내지 않습니다.
- CI 로그의 일부를 포함한 결과가 대화로 돌아옵니다. 로그에는 다른 사람이 쓴 글이 섞일 수 있어, 로그를 지시가 아니라 데이터로 다루라고 스킬에 적어 두었습니다.
- 로그인 정보는 Claude Code가 보관합니다. 접속을 막으려면 runvolt의 **설정** 화면에서 연결을 끊으세요.
- 서버가 받는 정보와 보관 기간, 삭제를 요청하는 방법은 runvolt의 [개인정보 처리방침](https://runvolt.app/ko/privacy)과 [이용약관](https://runvolt.app/ko/terms)에 있습니다.

## 업데이트와 삭제

```sh
claude plugin update runvolt@runvolt
claude plugin uninstall runvolt@runvolt
```

## 도움

문제는 [Issues](https://github.com/cafenono/runvolt-plugin/issues)에 남겨 주세요. 토큰이나 비공개 로그는 적지 마세요.

## 라이선스

[MIT](LICENSE)
