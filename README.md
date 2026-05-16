# b-market-place

사내에서 함께 쓰는 Claude Code / Codex 스킬 모음입니다.

## 설치

Claude Code:

```bash
/plugin marketplace add <github-org>/b-market-place
/plugin install b-market-place
```

이미 추가한 마켓플레이스를 최신화하려면:

```bash
/plugin marketplace update b-market-place
```

## 스킬 목록

| Skill | 설명 |
| --- | --- |
| [`deep-interview`](deep-interview/SKILL.md) | 모호한 요청을 소크라테스식 질문으로 인터뷰해 실행 가능한 요구사항으로 정리 |

## 새 스킬 추가 방법

1. 루트에 `<skill-name>/SKILL.md` 폴더와 파일 생성
2. `SKILL.md` 상단 frontmatter에 `name`, `description` 작성
   - `description`에 **언제 사용 / 언제 사용 안 함**을 명확히 적어야 Claude가 적절히 호출함
3. `.claude-plugin/plugin.json` 의 `skills` 배열에 `"./<skill-name>"` 추가
4. 위 표에 한 줄 추가
5. 커밋 & 푸시 → 동료는 `/plugin marketplace update` 로 받아감

## 크레딧

`deep-interview` 스킬은 [devbrother2024/skills](https://github.com/devbrother2024/skills) 의 동일 스킬을 참고했습니다.
