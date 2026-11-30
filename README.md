# 피클 오피스 · 승혁 님 작업실

피클 3대(블랙 · 블랙1 · 블랙2)의 데스크와 업무를 한 화면에서 보는 사무실 대시보드입니다.

- 주소: https://dhtmdgur02-cell.github.io/pickle-office/
- GitHub Pages 소스: `gh-pages` 브랜치 (`/` 루트)

## 파일

| 파일 | 역할 |
| --- | --- |
| `index.html` | 페이지 전체 (스타일·스크립트 포함) |
| `data.json` | 데스크 3개와 업무 목록. 화면은 이 파일만 읽는다 |

## data.json 고치기

`pickles` 는 좌석, `tasks` 는 업무 보드입니다.

- `pickles[].status.key` — `active`(가동 중) / `ready`(가동 준비 완료) / 그 밖(세팅 중)
- `tasks[].status` — `doing`(진행 중) / `waiting`(대기) / `done`(완료). 데스크의 진행·대기·완료 숫자는 이 값으로 자동 계산된다
- `tasks[].owners` — `black`, `black1`, `black2`, `seunghyeok`
- `tasks[].priority` — `high` / `normal` / `low`
- `updatedAt` — 헤더의 마지막 업데이트 시각 (KST 기준으로 표시)

## 배포

Pages 소스가 `gh-pages`로 잡혀 있어 `main`만 올리면 화면이 바뀌지 않는다. 두 브랜치를 같이 올린다.

```bash
git add -A && git commit -m "chore: 업무 보드 갱신"
git push origin main
git push -f origin main:gh-pages
```

## 새 업무 지시

페이지의 `새 업무 지시`에서 담당·제목·상세·우선순위를 넣으면 두 가지로 나간다.

1. **GitHub Issue로 등록** — `pickle-office` 저장소의 새 이슈 화면이 새 탭으로 열린다. 승혁 님이 GitHub에 로그인돼 있어야 하고, 열린 화면에서 한 번 더 등록을 눌러야 접수된다.
2. **지시문 복사** — `[업무지시 → 블랙1] 제목 …` 형식으로 클립보드에 담긴다. 피클 대화방에 붙여 넣어 쓰는 용도.
