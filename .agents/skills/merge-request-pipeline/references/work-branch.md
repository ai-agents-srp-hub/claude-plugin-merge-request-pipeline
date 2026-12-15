# 작업 브랜치 선택, `git worktree` 격리 및 수명주기 규칙

## 1. 명명 규칙

작업 브랜치는 `develop-yyyyMMdd-<랜덤 영문숫자 8자>` 형식을 따릅니다.

- **예시**: `develop-20261120-a7K2m9Q4`
- **정규식**: `^develop-[0-9]{8}-[A-Za-z0-9]{8}$`
- 접미사 8자에는 영문 대소문자(`[A-Za-z]`)와 숫자(`[0-9]`)가 각각 하나 이상 포함되어야 합니다. 특수문자는 제외합니다.
- OS 난수원(urandom 등)으로 8자를 생성하고, 두 문자 종류가 모두 포함되지 않으면 재생성합니다.

---

## 2. `git worktree` 기반 작업 공간 격리

메인 작업 디렉토리를 오염시키거나 다른 대화방과의 파일·인덱스 충돌(Race Condition)을 원천 차단하기 위해, **모든 작업은 대화방 전용 `git worktree` 공간에서 수행**합니다.

### 2.1. 워크트리 표준 경로
- **경로 규칙**: `~/.cache/claude/worktrees/<repo-name>/<work-branch>`
- **장점**: 메인 저장소 디렉토리 트리 내에 임시 폴더를 남기지 않으며, `.gitignore` 설정이 불필요합니다.

### 2.2. 워크트리 생성 및 기존 브랜치 연결 (하위 호환성 보장)
대화방에서 PR 작업 요청 시 다음 절차로 워크트리를 준비합니다:

```bash
REPO_NAME="$(basename "$(git rev-parse --show-toplevel)")"
WORKTREE_BASE="${HOME}/.cache/claude/worktrees/${REPO_NAME}"
TODAY="$(date +%Y%m%d)"
mkdir -p "$WORKTREE_BASE"

# 1) 활성 워크트리 목록 조회
EXISTING_WORKTREES="$(git worktree list)"

# 2) 현재 저장소에 이미 사용 중인 당일 작업 브랜치 탐색
CANDIDATE_BRANCH="$(git for-each-ref --format='%(refname:short)' refs/heads/ "refs/heads/develop-${TODAY}-*" | head -n 1)"

if [[ -n "$CANDIDATE_BRANCH" ]]; then
  # 2-1) 해당 브랜치가 이미 다른 워크트리에 점유되어 있는지 확인
  if echo "$EXISTING_WORKTREES" | grep -q "\[${CANDIDATE_BRANCH}\]"; then
    # 다른 대화방이 이미 점유 중인 경우 -> 새 브랜치로 격리 분기
    WORK_BRANCH="develop-${TODAY}-$(LC_ALL=C tr -dc 'a-zA-Z0-9' </dev/urandom | head -c 8)"
    WORKTREE_PATH="${WORKTREE_BASE}/${WORK_BRANCH}"
    git worktree add -b "$WORK_BRANCH" "$WORKTREE_PATH" origin/develop
  else
    # 점유되지 않은 기존 브랜치 -> 그대로 워크트리로 연결 (기존 작업 이어받기)
    WORK_BRANCH="$CANDIDATE_BRANCH"
    WORKTREE_PATH="${WORKTREE_BASE}/${WORK_BRANCH}"
    
    # 메인 디렉토리가 해당 브랜치를 체크아웃 중인 경우 develop으로 전환 후 연결
    CURRENT_MAIN_BRANCH="$(git rev-parse --abbrev-ref HEAD)"
    if [[ "$CURRENT_MAIN_BRANCH" == "$WORK_BRANCH" ]]; then
      git switch develop 2>/dev/null || git checkout develop
    fi
    git worktree add "$WORKTREE_PATH" "$WORK_BRANCH"
  fi
else
  # 2-2) 당일 브랜치가 없는 경우 -> 신규 브랜치 분기 생성
  WORK_BRANCH="develop-${TODAY}-$(LC_ALL=C tr -dc 'a-zA-Z0-9' </dev/urandom | head -c 8)"
  WORKTREE_PATH="${WORKTREE_BASE}/${WORK_BRANCH}"
  git worktree add -b "$WORK_BRANCH" "$WORKTREE_PATH" origin/develop
fi
```

---

## 3. 상태 및 날짜 기반 3대 수명주기 원칙

| 상황 | 판정 조건 | 행동 |
|---|---|---|
| **1) 진행 중인 작업** | 미머지 커밋, 열린 PR/MR 또는 작업 트리 변경사항 존재 | **기존 브랜치 100% 유지 (자정이 지나도 변경 금지)** |
| **2) 동일 날짜 후속 작업** | 이전 작업 완료 여부와 무관하게 시스템 날짜가 브랜치 날짜와 동일 | **기존 브랜치를 워크트리로 연결하여 재사용** (단, 타 대화방 미점유 시) |
| **3) 새 작업 시작 시 분기** | 이전 작업 완전 머지·동기화 완료 & 시스템 날짜 변경 | **develop 최신 상태로부터 신규 브랜치+워크트리 분기** |

### 원칙 1: 진행 중인 작업의 원자성(Atomicity) 보장
- 미머지 커밋이나 열린 PR이 있는 경우 자정이 지나 날짜가 변경되더라도 소스 브랜치를 절대 바꾸지 않습니다.

### 원칙 2: 동일 날짜 내 후속 작업 재사용
- 오늘 날짜(`$(date +%Y%m%d)`)와 브랜치 날짜가 일치하고 다른 대화방에서 점유하고 있지 않다면 기존 브랜치를 그대로 워크트리에 연결합니다.
- 단, 다른 대화방이 이미 해당 브랜치로 워크트리를 사용 중이라면 충돌 방지를 위해 즉시 새로운 브랜치를 분기합니다.

### 원칙 3: 파이프라인 완료 후 워크트리 자동 정리
- PR 머지 및 Fast-Forward 동기화가 완전히 완료되면, 해당 임시 워크트리 디렉토리를 안전하게 삭제합니다:
  ```bash
  git worktree remove "$WORKTREE_PATH"
  ```
- 비정상 종료 등으로 연결이 끊어진 워크트리가 남은 경우:
  ```bash
  git worktree prune
  ```
