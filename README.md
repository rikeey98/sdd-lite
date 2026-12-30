# SDD Lite

Claude Code와 OpenCode에서 **원하는 프로젝트에만** 명세 주도 개발(Spec-Driven Development)을 적용하는 한국어 스킬입니다. 간단한 수정은 바로 처리하고, 권한이나 API처럼 영향이 큰 변경은 구현 전에 사람이 검토할 수 있는 짧은 명세를 만듭니다.

| 언제 | 할 일 | 결과 |
| --- | --- | --- |
| PC에서 처음 한 번 | [초기화 스킬](sdd-init/SKILL.md)을 사용자 폴더에 저장 | 새 프로젝트에서 `sdd-init`을 호출할 수 있습니다. |
| 적용할 프로젝트마다 한 번 | 프로젝트를 열고 초기화 요청 | 해당 프로젝트에만 `sdd-lite`와 개발 규칙이 생깁니다. |
| 이후 매일 | 평소처럼 한국어로 개발 요청 | 변경의 영향에 맞춰 명세 작성과 검증을 진행합니다. |

초기화를 실행하지 않은 프로젝트에는 SDD 규칙을 추가하지 않습니다. 별도 제외 파일도 필요 없습니다.

## 1. Windows PC에 설치하기

Claude Code 또는 OpenCode가 로컬에서 이미 실행되는 환경을 기준으로 합니다. 두 도구를 함께 써도 기본 설정에서는 한 번만 설치하면 됩니다. OpenSpec CLI, Git, 추가 패키지는 필요 없습니다.

### 방법 A · 파일 탐색기로 설치

1. [SKILL.md 열기](sdd-init/SKILL.md)를 클릭한 뒤 GitHub 파일 화면의 **Download raw file** 버튼으로 내려받습니다. 페이지 전체를 HTML로 저장하지 마세요.
2. **Win + R**을 누르고 `%USERPROFILE%`을 입력한 뒤 Enter를 누릅니다. 내 사용자 폴더가 열립니다.
3. 그 안에 `.claude` → `skills` → `sdd-init` 폴더를 차례로 만듭니다. 이미 있는 폴더는 그대로 사용합니다.
4. 마지막 폴더에 내려받은 `SKILL.md`를 넣습니다. 파일 탐색기에서 **보기 → 표시 → 파일 확장명**을 켜면 `SKILL.md.txt`로 잘못 저장됐는지 확인할 수 있습니다.

```text
C:\Users\내계정\
└── .claude\
    └── skills\
        └── sdd-init\
            └── SKILL.md
```

> 이름에 주의하세요. PC에 넣는 폴더는 `sdd-init`입니다. `sdd-lite`는 초기화할 때 프로젝트 안에 생성됩니다.

### 방법 B · PowerShell로 설치

방법 A를 마쳤다면 이 단계는 건너뜁니다. 인터넷에 연결된 PC에서 일반 PowerShell을 열고 아래 블록을 한 번에 붙여넣습니다. Markdown만 내려받으며 기존 파일이 있으면 덮어쓰지 않습니다.

```powershell
$folder = Join-Path $HOME '.claude\skills\sdd-init'
$file = Join-Path $folder 'SKILL.md'
$url = 'https://raw.githubusercontent.com/rikeey98/sdd-lite/main/sdd-init/SKILL.md'
if (Test-Path -LiteralPath $file) {
    Write-Host "이미 설치되어 있습니다. $file"
} else {
    New-Item -ItemType Directory -Path $folder -Force -ErrorAction Stop | Out-Null
    Invoke-WebRequest -UseBasicParsing -Uri $url -OutFile $file -ErrorAction Stop
    Get-Content -LiteralPath $file -Encoding UTF8 -TotalCount 2
}
```

새로 설치했다면 마지막에 `---`와 `name: sdd-init`이 표시됩니다. 두 방법 모두 아래 명령으로 설치 위치를 확인할 수 있습니다.

```powershell
Test-Path -LiteralPath "$HOME\.claude\skills\sdd-init\SKILL.md"
```

`True`이면 파일이 있습니다. 도구가 실제로 인식했는지는 다음 단계에서 확인하세요.

**폐쇄망**에서는 승인된 경로로 검토한 Markdown 파일만 반입해 방법 A를 따릅니다. 스킬 자체에 통신 코드가 없더라도 사용하는 에이전트와 모델의 통신·보안 설정은 별도입니다.

**macOS·Linux·WSL**에서는 에이전트를 실행하는 환경의 `~/.claude/skills/sdd-init/SKILL.md`에 저장합니다. Windows와 WSL의 홈 폴더가 서로 다를 수 있습니다.

## 2. 원하는 프로젝트에서 한 번 실행하기

먼저 작업할 프로젝트의 최상위 폴더를 엽니다. 예를 들어 `C:\dev\my-app`을 설정하려면 상위 폴더인 `C:\dev`가 아닌 `my-app`에서 시작하세요. 기존 프로젝트라면 작업 중인 변경을 먼저 확인해 두면 초기화 결과를 구분하기 쉽습니다.

### Claude Code

프로젝트 폴더에서 Claude Code를 열고 **Claude Code 대화 입력창**에 다음 명령을 입력합니다.

```text
/sdd-init
```

### OpenCode

같은 프로젝트에서 Claude Code로 이미 초기화했다면 다시 실행할 필요가 없습니다. OpenCode에서 처음 시작한다면 **OpenCode 대화 입력창**에 다음과 같이 요청합니다.

```text
sdd-init 스킬을 불러와서 현재 프로젝트에 SDD Lite를 적용해 줘.
기존 지침은 유지하고, 변경한 파일 경로를 알려 줘.
```

### 적용 결과 확인

기존 규칙이 없는 프로젝트라면 다음 파일이 생깁니다.

```text
my-app/
├── AGENTS.md                         작업 규모 판단 규칙
├── CLAUDE.md                         공통 규칙을 읽는 @AGENTS.md 한 줄
└── .claude/skills/sdd-lite/SKILL.md   명세 양식과 개발 절차
```

기존에 `CLAUDE.md`만 있는 프로젝트는 해당 파일에 규칙을 추가할 수 있습니다. 기존 규칙이나 동명 스킬과 충돌하면 차이를 먼저 확인합니다. 같은 설정을 다시 실행하면 중복 추가하지 않도록 설계했습니다. 초기화 직후에는 `sdd/`가 없어도 정상입니다.

프로젝트에서 새 대화를 열고 아래처럼 물어보세요. **파일을 바꾸지 않고** 동작을 점검할 수 있습니다.

> 이 프로젝트의 개발 규칙을 읽고 ‘주석 오타 수정’과 ‘관리자 전용 메뉴를 일반 사용자에게 공개’ 요청을 각각 어떻게 처리할지 설명해 줘. 파일은 수정하지 마.

첫 요청은 바로 수정하고, 두 번째 요청은 권한 변경이므로 구현 전에 명세를 검토하겠다고 답하면 됩니다.

## 3. 평소에는 이렇게 사용합니다

스킬 이름을 매번 입력할 필요가 없습니다. 수정 줄 수보다 동작이 얼마나 달라지는지를 기준으로 판단합니다.

| 요청 예시 | 처리 흐름 |
| --- | --- |
| “버튼 문구의 오타를 고쳐 줘.” | 바로 수정하고 확인합니다. 별도 명세는 만들지 않습니다. |
| “이미 불러온 목록에서 실패만 보는 체크박스를 추가해 줘. 처음엔 끄고, 실패가 없으면 빈 목록을 보여 줘.” | 간편 변경안을 작성하고 구현합니다. 검증을 통과하면 명세에 반영하고 마감합니다. |
| “공개 API의 날짜 형식을 변경해 줘.” | 기존 동작과 변경 후 예시를 보여주고 미정 사항을 질문합니다. 승인 후 구현합니다. |

**검토가 필요한 작업**은 다음처럼 이어가면 됩니다.

1. “변경 전후를 예시로 보여 줘. 아직 코드는 수정하지 마.”
2. “이 명세로 승인할게. 구현하고 테스트해 줘.”
3. “검증 결과 확인했어. 현재 명세에 반영하고 마감해 줘.”

테스트가 실패했거나 실행되지 않은 경우에는 변경안을 진행 중으로 남깁니다. 자동 판단과 승인 절차는 에이전트가 읽는 지침입니다. 중요한 작업에는 팀의 코드 리뷰와 테스트도 유지하세요.

### 문서는 어디에 남나요?

| 경로 | 확인할 내용 |
| --- | --- |
| `sdd/changes/<변경명>.md` | 진행 중인 변경의 목적, 기대 결과, 검증 상태 |
| `sdd/specs/<기능>.md` | 검증 후 반영된 현재 동작 |
| `sdd/archive/<날짜>-<변경명>.md` | 완료된 변경과 검증 이력 |

## 4. 문제가 생기면

- **Claude Code에서 명령이 안 보여요.** 파일명과 경로를 확인한 뒤 새 세션에서 `/skills`를 확인하세요. `CLAUDE_CONFIG_DIR`을 바꿨다면 해당 디렉터리 아래 `skills/sdd-init/SKILL.md`를 사용합니다.
- **OpenCode에서만 못 찾아요.** Claude 호환 경로가 비활성화되어 있는지 확인하세요. 필요한 경우 초기화 파일을 `~/.config/opencode/skills/sdd-init/SKILL.md`에 두세요. 프로젝트 규칙까지 읽히는지 위의 읽기 전용 질문으로 다시 확인하세요.
- **새 프로젝트에서 지금도 자동으로 적용돼요.** 기존 전역 규칙이나 상위 폴더의 지침, 전역 `sdd-lite` 복사본이 있는지 확인하세요. 초기화 스킬만 전역에 두는 것이 기본 구성입니다.
- **업데이트하려면?** 새 초기화 파일을 기존 파일과 비교한 뒤 교체하세요. 이미 초기화한 프로젝트의 복사본은 자동으로 바뀌지 않습니다. 기존 설정과 차이가 있으면 별도로 검토해 반영하세요.
- **한 프로젝트에서만 끄려면?** 초기화 때 추가된 `<!-- sdd-lite:start -->`부터 `<!-- sdd-lite:end -->`까지의 규칙과 프로젝트의 `.claude/skills/sdd-lite/`를 확인해 제거하세요. 초기화가 추가한 `@AGENTS.md`가 다른 지침에도 필요한지 확인하세요. 기존 규칙과 `sdd/` 이력은 유지할 수 있습니다.

## 도구별 공식 문서

[Claude Code 스킬](https://code.claude.com/docs/en/skills) · [Claude Code 프로젝트 지침](https://code.claude.com/docs/en/memory) · [OpenCode 스킬](https://opencode.ai/docs/skills/) · [OpenCode 프로젝트 지침](https://opencode.ai/docs/instructions/)
