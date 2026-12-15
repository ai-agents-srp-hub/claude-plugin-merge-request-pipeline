# claude-plugin-merge-request-pipeline

> **Anthropic Claude Code Plugin (단일 기능)** — `ai-agents-srp-hub` 독립 저장소

## 개요

git worktree 격리 환경 기반으로 작업 브랜치(develop-yyyyMMdd-{랜덤8자})에서 develop 및 main 브랜치로의 순차 PR/MR 생성, 머지 완료 실시간 감지(구독) 및 Fast-Forward 동기화 파이프라인을 제공하는 Claude Code 플러그인입니다.

## 포함 스킬

- `.agents/skills/merge-request-pipeline/SKILL.md`

## 설치 및 연결

```bash
git clone git@github.com:ai-agents-srp-hub/claude-plugin-merge-request-pipeline.git
```

- 저장소 주소: `https://github.com/ai-agents-srp-hub/claude-plugin-merge-request-pipeline`

## 검증

PR 및 `main` 브랜치 푸시 시 `.github/workflows/validate-srp.yml` 워크플로우가 매니페스트 JSON 문법 및 스킬 디렉토리/프론트매터 이름 정합성을 자동 검증합니다.

## 라이선스

Apache License 2.0 ([LICENSE](./LICENSE))
