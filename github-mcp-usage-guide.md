# GitHub MCP Server 사용법 가이드

GitHub MCP (Model Context Protocol) Server는 AI 도구들이 GitHub 플랫폼에 직접 연결될 수 있게 해주는 도구입니다. AI 에이전트, 어시스턴트, 챗봇이 저장소와 코드 파일을 읽고, 이슈와 PR을 관리하며, 코드를 분석하고, 워크플로우를 자동화할 수 있게 해줍니다.

## 📋 사용 가능한 도구셋 (Toolsets)

GitHub MCP는 기능별로 그룹화된 여러 도구셋을 제공합니다:

### 1. **Context** (컨텍스트)
- `get_me`: 현재 사용자 프로필 정보 가져오기

### 2. **Repositories** (저장소)
- `create_repository`: 새 저장소 생성
- `fork_repository`: 저장소 포크
- `search_repositories`: 저장소 검색
- `get_file_contents`: 파일/디렉토리 내용 보기
- `create_or_update_file`: 파일 생성/수정
- `delete_file`: 파일 삭제
- `push_files`: 여러 파일 한번에 푸시
- `create_branch`: 새 브랜치 생성
- `list_branches`: 브랜치 목록
- `get_commit`: 커밋 상세 정보
- `list_commits`: 커밋 히스토리
- `search_code`: 코드 검색

### 3. **Issues** (이슈)
- `create_issue`: 새 이슈 생성
- `list_issues`: 이슈 목록
- `get_issue`: 이슈 상세 정보
- `update_issue`: 이슈 수정
- `add_issue_comment`: 이슈에 댓글 추가
- `search_issues`: 이슈 검색

### 4. **Pull Requests** (풀 리퀘스트)
- `create_pull_request`: 새 PR 생성
- `list_pull_requests`: PR 목록
- `get_pull_request`: PR 상세 정보
- `update_pull_request`: PR 수정
- `merge_pull_request`: PR 병합
- `get_pull_request_files`: PR 변경 파일 목록
- `get_pull_request_diff`: PR 차이점 보기

### 5. **GitHub Actions** (CI/CD)
- `list_workflows`: 워크플로우 목록
- `list_workflow_runs`: 워크플로우 실행 내역
- `get_workflow_run`: 워크플로우 실행 상세
- `run_workflow`: 워크플로우 실행
- `cancel_workflow_run`: 워크플로우 취소

### 6. **Code Security** (코드 보안)
- `list_code_scanning_alerts`: 코드 스캐닝 알림 목록
- `get_code_scanning_alert`: 특정 코드 스캐닝 알림 상세

### 7. **Dependabot** (의존성 관리)
- `list_dependabot_alerts`: Dependabot 알림 목록
- `get_dependabot_alert`: 특정 Dependabot 알림 상세

### 8. **Discussions** (토론)
- `list_discussions`: 토론 목록
- `get_discussion`: 토론 상세 정보
- `get_discussion_comments`: 토론 댓글

### 9. **Notifications** (알림)
- `list_notifications`: 알림 목록
- `dismiss_notification`: 알림 해제
- `mark_all_notifications_read`: 모든 알림 읽음 처리

### 10. **Users** (사용자)
- `search_users`: 사용자 검색

### 11. **Organizations** (조직)
- `search_orgs`: 조직 검색

## 🛠️ 사용법 예시

### 저장소 관리
```
"내 저장소 목록을 보여줘"
"새로운 저장소 'my-project'를 만들어줘"
"example.txt 파일의 내용을 보여줘"
"새 브랜치 'feature/login'을 만들어줘"
```

### 이슈 관리
```
"새 이슈를 만들어줘: '버그 수정 필요'"
"열린 이슈 목록을 보여줘"
"이슈 #5에 댓글을 추가해줘"
"이슈 #10을 닫아줘"
```

### 풀 리퀘스트
```
"feature 브랜치에서 main으로 PR을 만들어줘"
"PR #10의 변경사항을 보여줘"
"PR #15를 병합해줘"
"PR에 리뷰를 추가해줘"
```

### 코드 검색
```
"이 저장소에서 'function' 키워드를 검색해줘"
"Python 파일에서 'import pandas'를 찾아줘"
"GitHub 전체에서 'react hooks' 코드를 검색해줘"
```

### GitHub Actions
```
"CI 워크플로우 상태를 확인해줘"
"마지막 빌드가 실패한 이유를 알려줘"
"테스트 워크플로우를 다시 실행해줘"
"워크플로우 로그를 보여줘"
```

### 보안 및 의존성
```
"코드 스캐닝 알림을 확인해줘"
"Dependabot 알림을 보여줘"
"보안 취약점이 있는지 확인해줘"
```

## 🔧 고급 기능

### 1. **도구셋 선택**
특정 기능만 활성화할 수 있습니다:
```bash
# 저장소와 이슈만 활성화
--toolsets repos,issues

# 모든 기능 활성화
--toolsets all
```

### 2. **읽기 전용 모드**
```bash
--read-only
```

### 3. **동적 도구셋**
필요에 따라 도구를 동적으로 활성화:
```bash
--dynamic-toolsets
```

### 4. **GitHub Enterprise 지원**
```bash
# GitHub Enterprise Server
--gh-host https://your-github-enterprise.com

# GitHub Enterprise Cloud
--gh-host https://yoursubdomain.ghe.com
```

## 📖 설정 예시

### VS Code 설정 (Remote MCP Server)
```json
{
  "servers": {
    "github": {
      "type": "http",
      "url": "https://api.githubcopilot.com/mcp/"
    }
  }
}
```

### Docker를 사용한 로컬 설정
```json
{
  "mcp": {
    "servers": {
      "github": {
        "command": "docker",
        "args": [
          "run", "-i", "--rm",
          "-e", "GITHUB_PERSONAL_ACCESS_TOKEN",
          "ghcr.io/github/github-mcp-server"
        ],
        "env": {
          "GITHUB_PERSONAL_ACCESS_TOKEN": "${input:github_token}"
        }
      }
    }
  }
}
```

## 🔐 보안 고려사항

### Personal Access Token (PAT) 관리
- **최소 권한**: 필요한 권한만 부여
  - `repo`: 저장소 작업용
  - `read:packages`: Docker 이미지 접근용
- **정기 교체**: 토큰을 주기적으로 업데이트
- **버전 관리 제외**: 토큰을 git에 커밋하지 않기
- **환경 변수 사용**: `.env` 파일이나 환경 변수로 관리

### 파일 권한 설정
```bash
# 설정 파일 권한 제한
chmod 600 ~/.your-app/config.json
```

## 💡 실용적인 워크플로우 예시

### 1. 새 기능 개발
```
1. "feature/new-login 브랜치를 만들어줘"
2. "login.js 파일을 생성해줘"
3. "변경사항을 커밋해줘"
4. "main 브랜치로 PR을 만들어줘"
```

### 2. 버그 트래킹
```
1. "버그 관련 이슈를 검색해줘"
2. "새 버그 이슈를 만들어줘"
3. "이슈에 라벨을 추가해줘"
4. "담당자를 할당해줘"
```

### 3. 코드 리뷰
```
1. "PR #10의 변경사항을 보여줘"
2. "PR에 리뷰 댓글을 추가해줘"
3. "코드 품질 검사 결과를 확인해줘"
4. "PR을 승인하고 병합해줘"
```

## 🚀 시작하기

1. **GitHub Personal Access Token 생성**
2. **MCP 호스트 애플리케이션에 설정 추가**
3. **필요한 권한 설정**
4. **첫 번째 명령 실행해보기**

GitHub MCP Server를 통해 자연어로 GitHub 작업을 자동화하고 효율적인 개발 워크플로우를 구축하세요!

---

*이 문서는 GitHub MCP Server 공식 문서를 기반으로 작성되었습니다.*
