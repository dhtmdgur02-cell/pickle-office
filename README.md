# 피클 오피스 3.0 · 승혁 님 작업실

블랙 · 그린 · 레드 세 피클이 **지금 무엇을 하는지** 한 화면에서 보는 실시간 업무판입니다.
웹에서 바로 업무를 지시하면 GitHub 이슈로 등록되고, 열린 이슈가 보드에 실시간으로 뜹니다.

- 주소: https://dhtmdgur02-cell.github.io/pickle-office/
- GitHub Pages 소스: `gh-pages` 브랜치 (`/` 루트)

## 화면

| 위치 | 내용 |
| --- | --- |
| 상단 바 | 리셋 타이머(매일 04:00 KST까지 남은 시간) · `⚡ 업무 지시하기`(지시 폼으로 이동) |
| **3인 라이브 워크 카드** | 블랙 · 그린 · 레드 각자의 **상태**와 **지금 하는 핵심 업무 1줄**, **세부 진행 내역**(체크리스트), 진행률, `⚡ 지시` 버튼 |
| **업무 지시 폼** | 담당 피클 · 우선순위 · 제목 · 상세 → `GitHub 이슈로 등록`(새 탭) 또는 `본문 복사` |
| 좌측 층별 안내 | 3F 홈픽77 스튜디오 / 2F 나스닥·블로그 / 1F 쿠팡·운영. 누르면 도면에서 그 구역만 남는다 |
| 중앙 도면 | 순수 SVG 아이소메트릭 사무실. 책상 위 말풍선에 상태·핵심 업무, 아래 이름표. 구역을 누르면 상세 + `이 피클에게 지시하기` |
| 우측 레일 | 사무실 사람들(상태·현재 업무·일일 사용량) · 활동 로그 · 범례 |
| 하단 | 업무 보드(진행 중 / 대기 / 완료) · **실시간 업무 지시 보드**(GitHub 열린 이슈) |

모바일(390px)에서는 라이브 카드 → 지시 폼 → 도면 → 층별 안내 → 사람들 → 보드 순서입니다.

## 업무 지시 → GitHub 이슈

`issues/new` URL을 만들어 새 탭에서 연다. 제목은 `[업무지시 → 그린] …`, 라벨은 담당(`black` / `green` / `red`)과
`urgent`(급함)가 붙고, 본문에 담당·우선순위·상세가 들어간다. 새 탭에서 **Create**를 눌러야 접수된다.

보드는 `https://api.github.com/repos/dhtmdgur02-cell/pickle-office/issues?state=open` 을 2분마다 읽어
라벨(또는 제목 앞 `[업무지시 → …]`)로 담당을 나눠 표시한다. 라벨이 없으면 `담당 미지정`에 모인다.
이슈에 `doing` 라벨을 달면 `진행 중`, 없으면 `대기`로 보인다. API가 막히면 안내 문구를 띄우고,
직전에 받아 둔 목록(브라우저 sessionStorage)이 있으면 그 목록과 시각을 함께 보여 준다.

## 사용량 게이지

앱 API로 자동 조회할 수 없어 `data.json`의 `usage.default`를 기본값으로 쓰고,
카드의 `조정` 슬라이더로 바꾼 값은 브라우저 `localStorage`에 저장된다.
저장 키에 날짜가 들어가므로 **매일 04:00 KST에 자동으로 기본값으로 돌아간다**.

## 파일

| 파일 | 역할 |
| --- | --- |
| `index.html` | 페이지 전체 (스타일·SVG 도면·스크립트 포함) |
| `data.json` | 층·구역·피클·활동 로그·업무 목록. 화면은 이 파일만 읽는다 |

## data.json 고치기

- `pickles[].status` — `{key, label}`. `key`는 `active`(가동 중) / `standby`(작업 대기) / `research`(리서치 중) / `off`
- `pickles[].headline` — 카드와 말풍선에 크게 나오는 **핵심 업무 1줄**
- `pickles[].note` — 카드의 한 줄 보조 설명, `brief` — 모바일 말풍선용 짧은 문구
- `pickles[].steps` — `[{t, done}]` 세부 진행 내역(체크리스트), `progress` — `{done, total}`
- `pickles[].bubblePos` / `tagPos` — 도면 위 말풍선·이름표 위치(%)
- `pickles[].usage.default` — 일일 사용량 기본 %
- `zones[].labelPos` — 도면 구역 라벨 위치(%)
- `activity` — 활동 로그(최신 순), `kind`는 `done` / `info` / `waiting`
- `tasks[].status` — `doing` / `waiting` / `done`, `zone` — `ops` / `studio` / `research` / `lounge`
- `tasks[].owners` — `black`, `black1`(그린), `black2`(레드), `seunghyeok`
- `issues` — 저장소·페이지당 개수·라벨 이름

## 배포

Pages 소스가 `gh-pages`로 잡혀 있어 `main`만 올리면 화면이 바뀌지 않는다. 두 브랜치를 같이 올린다.

```bash
git add -A && git commit -m "feat: 3.0 실시간 업무판"
git push origin main
git push origin main:gh-pages
```

## 도면 수정

도면은 `index.html` 안의 SVG(`<g id="world">`)로, 파이썬 생성기로 만들었다. 손으로 고칠 때는 구역 그룹
`<g class="zone" data-zone="…">` 단위로 움직이면 된다. 말풍선·이름표는 `data.json` 위치값으로 그려진다.
