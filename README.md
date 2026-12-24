# 🏆 크리스마스 이브 풀리그 실시간 점수판

단일 HTML 파일(`index.html`)로 구성된 다크 모드 인터랙티브 풀리그 점수판 웹 앱입니다.  
GitHub Pages를 통해 정적 배포되어 별도 서버 없이 브라우저에서 바로 사용할 수 있습니다.

- **라이브 URL**: https://godongwon.github.io/chrismas_score/
- **저장소**: https://github.com/Godongwon/chrismas_score
- **로컬 경로**: `C:\Users\M\Downloads\chrismas_score`

---

## 주요 기능

1. **확장 가능한 리그 설정 (`⚙️ 설정` 팝업)**
   - **팀 개수**: 2 ~ 8팀 (`A` ~ `H`팀, 팀별 고유 컬러 자동 배정)
   - **팀 이름 설정**: 설정 팝업 내에서 입력·수정 (팀 이름만 변경 시 기존 경기 점수 유지)
   - **라운드 수**: 1 ~ 10라운드 (라운드당 `N*(N-1)/2` 풀리그 대진표 자동 생성, 3팀일 때는 `B vs C`, `A vs C`, `A vs B` 순서 유지)

2. **점수 및 순위 계산 (`📖 점수규칙` 팝업)**
   - **기본 승점**: 승리 `+3점`, 패배 `0점`
   - **원정 우세 가산점 (`+1점`)**: 각 라운드(예: 1라운드 A팀 게임)에서 홈팀보다 승리 횟수가 더 많은 원정팀에게 라운드당 `+1점` 자동 가산
   - **순위 결정 기준**: ① 총 승점(기본 승점 + 가산점) → ② 라운드 득실차(득 − 실) → ③ 연장전 승자 → ④ 가산점 → ⑤ 총 득점 순

3. **라운드별 경기 방식 및 자동 정렬**
   - 각 라운드마다 `3판 2선`, `5판 3선`, `7판 4선`, `한판승부`, **`N팀 중 1팀 승`(전원 생존전)** 개별 선택 가능
   - **전원 생존전(`ffa`)**: 경기 수 드롭박스(1~10경기)로 횟수를 설정하고, 경기별 최종 생존 1팀을 클릭해 승점(+3)·패배·득실·원정 가산점을 자동 집계
   - 목표 승수 달성 시 승자 자동 판정 및 진행률(`0 / N 경기 완료`) 업데이트
   - 라운드의 모든 경기가 완료되면 해당 라운드에 `✅ 완료` 배지가 붙고 자동으로 맨 아래로 이동하며, 다음 진행 라운드가 최상단으로 올라옴

4. **1위 동률 연장전 룰렛 & 2팀 결승 라운드**
   - 1위 동률 발생 시 순위표 상단에 `⚠️ 1위 동률 — 룰렛 🎡` 버튼 표시
   - 클릭 시 캔버스 돌림판 팝업이 열리며(항목 수정 가능), 당첨된 게임으로 동률 2팀만의 **연장전 결승 라운드**가 최상단에 추가됨
   - 연장전 승자가 나오면 종합 순위 1위가 자동 확정됨

5. **UI / 편의 기능**
   - **다크 모드 e스포츠 글래스모피즘**: Pretendard 폰트, 은은한 눈 내리는 배경(`#snowCanvas`), 데스크톱(`1280px+`) 기본 18px 스케일 및 `max-w-[1680px]` 풀와이드 레이아웃
   - **스크롤 고정 순위표**: PC 화면 오른쪽 사이드바(`lg:sticky lg:top-6`)에 실시간 종합 순위 고정
   - **텍스트 점수판 복사 (`📋 점수판 복사`)**: 카톡·디스코드 공유용 텍스트 포맷으로 클립보드 복사
   - **자동 저장**: `localStorage` 키 `xmas_eve_3v3_scoreboard_v1`에 상태 자동 저장

---

## 기술 스택 & 구조

- **단일 파일**: `index.html` (HTML + Tailwind Play CDN + Vanilla JS)
- **외부 의존성**:
  - `https://cdn.tailwindcss.com`
  - `https://cdn.jsdelivr.net/gh/orioncactus/pretendard@v1.3.9/dist/web/static/pretendard.min.css`
- **상태 구조 (`state`)**:
  ```js
  {
    teamCodes: ['A', 'B', 'C'],
    teams: { A: '', B: '', C: '' },
    rounds: [
      {
        id: 1,
        time: '15:00',
        owner: 'A',
        format: 'bo3', // 'bo1' | 'bo3' | 'bo5' | 'bo7' | 'ffa'
        ffaCount: 1, // 1 ~ 10 (ffa 모드 경기 수)
        ffaWinners: [null], // 각 생존전 경기별 우승 팀 코드
        matches: [
          { id: 'r1m1', left: 'B', right: 'C', leftScore: 0, rightScore: 0 }
        ]
      }
    ],
    overtime: null // { active, left, right, game, format, leftScore, rightScore }
  }
  ```

---

## 배포 방법

`main` 브랜치에 푸시하면 GitHub Pages가 자동으로 빌드 및 배포합니다.

```powershell
git add index.html README.md
git commit -m "Update scoreboard"
git push origin main
```
