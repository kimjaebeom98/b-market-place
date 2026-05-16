# b-market-place

사내에서 함께 쓰는 Claude Code 스킬 마켓플레이스입니다. 필요한 플러그인만 골라서 설치할 수 있습니다.

## 설치

Claude Code 안에서:

```bash
# 1) 마켓플레이스 등록 (한 번만)
/plugin marketplace add kimjaebeom98/b-market-place

# 2) 필요한 플러그인만 골라서 설치
/plugin install deep-interview@b-market-place
```

마켓플레이스 갱신:

```bash
/plugin marketplace update b-market-place
```

## 플러그인 목록

| Plugin | 설명 | 설치 |
| --- | --- | --- |
| [`deep-interview`](plugins/deep-interview/) | 모호한 요청을 소크라테스식 질문으로 인터뷰해 실행 가능한 요구사항으로 정리 | `/plugin install deep-interview@b-market-place` |

## 새 플러그인 추가 방법

1. `plugins/<plugin-name>/` 폴더 생성
2. 그 안에 다음 구조로 파일 작성:
   ```
   plugins/<plugin-name>/
   ├── .claude-plugin/
   │   └── plugin.json              # {name, version, description}
   └── skills/
       └── <skill-name>/
           └── SKILL.md             # frontmatter: name, description
   ```
3. 루트 `.claude-plugin/marketplace.json` 의 `plugins` 배열에 항목 추가:
   ```json
   {
     "name": "<plugin-name>",
     "source": "./plugins/<plugin-name>",
     "description": "...",
     "version": "0.1.0"
   }
   ```
4. 위 표에 한 줄 추가
5. 커밋 & 푸시 → 동료는 `/plugin marketplace update b-market-place` 로 받아감

### SKILL.md frontmatter 작성 팁

`description` 에 **언제 사용 / 언제 사용하지 않음** 을 명확히 적어야 Claude 가 적절한 타이밍에 호출합니다.

```markdown
---
name: my-skill
description: |
  무엇을 하는 스킬인지 한 문장.
  사용자가 X, Y 를 요청하거나 Z 상황일 때 사용한다.
  단순 작업, 작은 변경처럼 부를 가치가 낮은 경우엔 사용하지 않는다.
---
```

## 크레딧

`deep-interview` 스킬은 [devbrother2024/skills](https://github.com/devbrother2024/skills) 의 동일 스킬을 참고했습니다.
