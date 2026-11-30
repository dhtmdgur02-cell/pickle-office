# 피클 오피스 · 승혁 님 작업실

블랙 · 그린 · 레드 세 피클이 일하는 사무실을 아이소메트릭 도면으로 보는 대시보드입니다.

- 주소: https://dhtmdgur02-cell.github.io/pickle-office/
- GitHub Pages 소스: `gh-pages` 브랜치 (`/` 루트)

## 화면

| 위치 | 내용 |
| --- | --- |
| 상단 바 | 리셋 타이머(매일 04:00 KST까지 남은 시간, 초 단위) · `새 업무 지시` |
| 좌측 층별 안내 | 3F 홈픽77 스튜디오 / 2F 나스닥·블로그 / 1F 쿠팡·운영. 누르면 도면에서 그 구역만 남기고 나머지가 흐려지고, 그 층의 업무가 펼쳐진다 |
| 중앙 도면 | 순수 SVG 아이소메트릭 사무실. 캐릭터·구역을 누르면 상세, `＋ / － / ⟲`로 확대·축소 |
| 우측 레일 | 사무실 사람들(상태·현재 작업·일일 사용량) · 활동 로그 · 어디서 무엇을 하나 |
| 하단 | 업무 보드(진행 중 / 대기 / 완료) |

모바일(390px)에서는 도면이 상단에 꽉 차게 오고, 그 아래로 층별 안내 → 사람들 → 활동 로그 → 범례 → 업무 보드 순서입니다.

## 사용량 게이지

앱 API로 자동 조회할 수 없어 `data.json`의 `usage.default`를 기본값으로 쓰고,
카드의 `조정`을 눌러 나온 슬라이더로 바꾼 값은 브라우저 `localStorage`에 저장됩니다.
저장 키에 날짜가 들어가므로 **매일 04:00 KST에 자동으로 기본값으로 돌아갑니다**.
앱의 `나의 피클`에서 확인한 값을 그대로 넣으면 됩니다.

## 파일

| 파일 | 역할 |
| --- | --- |
| `index.html` | 페이지 전체 (스타일·SVG 도면·스크립트 포함) |
| `data.json` | 층·구역·피클·활동 로그·업무 목록. 화면은 이 파일만 읽는다 |

## data.json 고치기

- `floors` — 좌측 층 카드. `zone`이 도면 구역과 연결된다.
- `zones` — 도면 구역. `desc`는 구역 상세 창에, `people`은 하이라이트에 쓰인다.
- `pickles[].status.key` — `active`(가동 중) / `ready`(준비 완료) / 그 밖(세팅 중)
- `pickles[].accent` — `blue` / `green` / `red` / `wood` (캐릭터·배지 색)
- `pickles[].usage.default` — 일일 사용량 기본 %
- `activity` — 활동 로그. 최신 순으로 넣고 `kind`는 `done` / `info` / `waiting`
- `tasks[].status` — `doing` / `waiting` / `done`
- `tasks[].zone` — `ops` / `studio` / `research` / `lounge` (층 카드·보드 칩에 표시)
- `tasks[].owners` — `black`, `black1`(그린), `black2`(레드), `seunghyeok`
- `tasks[].priority` — `high` / `normal` / `low`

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
2. **지시문 복사** — `[업무지시 → 그린] 제목 …` 형식으로 클립보드에 담긴다. 피클 대화방에 붙여 넣어 쓰는 용도.

## 도면 수정

도면은 `index.html` 안의 SVG(`<g id="world">`)로, 파이썬 생성기로 만들었다. 손으로 고칠 때는 구역 그룹
`<g class="zone" data-zone="…">` 단위로 움직이면 된다.
