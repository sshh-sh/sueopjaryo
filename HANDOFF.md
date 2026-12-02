# 수업자료용 — 인수인계 (다른 PC에서 이어서 작업하기)

**새 PC에서는 이 파일부터 읽으세요.** 결정 과정과 화면 설계는 `기획서.md`, 배포 절차는 `배포안내.md`에 있습니다.
마지막 갱신: 2026-12-02 · 앱 **v.8** · 수업자료용 GAS 배포 버전 2 (v.7의 `units` 요청은 GAS에 아직 미배포 — 앱은 진도표를 gviz JSONP로 직접 읽어서 필요 없음)

---

## 1. 한눈에
| 항목 | 값 |
|---|---|
| 사이트 | https://sshh-sh.github.io/sueopjaryo/ |
| GitHub | `sshh-sh/sueopjaryo` (main, 공개) |
| 구글 시트 | `15guvRV5h9kD1iTyoIjDbPaBDDe0OaiqNeV15ILx_3_E` (일해용!과 같은 파일) |
| 원본 탭 | **수업자료** (gid `1635305994`) — A 대주제 · B 소주제 · C 제목 · D URL · E 관련 단원 · F 메모 · G 영상길이 |
| 앱이 만든 탭 | `수업자료_백업`(쓰기 직전 내용) · `수업자료_사용기록`(반 체크) · `수업자료_설정`(수업하는 반·대주제 아이콘) |
| 읽기만 하는 탭 | **진도표** (gid `2096007933`) — 관련 단원 판단용. 절대 쓰지 않음 |
| GAS 프로젝트 | script.google.com 의 **수업자료용** (독립 프로젝트, 시트 메뉴의 Apps Script 아님) |
| GAS 웹앱 | `https://script.google.com/macros/s/AKfycbySBH8aDiXdqy3tE4_r4kr8QqqcerIyXXDa4n3_Z5BCJZ8uaT-5_A4sFhxThxiFkyg/exec` (`app.js`의 `GAS_URL_DEPLOYED`) |
| GAS 고급 서비스 | **YouTube Data API v3** (식별자 `YouTube`) — 영상 길이용, 권한 허용 완료 |

## 2. 새 PC 준비
```powershell
cd C:\Users\user\Downloads\연구학교코딩
git clone https://sshh-sh@github.com/sshh-sh/sueopjaryo.git
```
- push: `git push https://sshh-sh@github.com/sshh-sh/sueopjaryo.git main` (계정 sshh-sh, git config는 건드리지 않기)
- 내 PC에서 보기·시험: Node.js만 있으면 됩니다.
  - `node dev/devserver.js` → http://localhost:3002 (진짜 `apps_script.gs`를 **가짜 시트** 위에서 실행)
  - 가짜 시트는 `수업자료_정리본.csv` + `tools/sheet.csv`로 시작하는데, 둘 다 **개인 자료라 저장소에 없음**(.gitignore).
  - 새 PC에서는 아래처럼 진짜 시트에서 내려받아 만들면 됩니다(공개 링크라 로그인 불필요).
    ```powershell
    curl -L -o 수업자료_정리본.csv "https://docs.google.com/spreadsheets/d/15guvRV5h9kD1iTyoIjDbPaBDDe0OaiqNeV15ILx_3_E/export?format=csv&gid=1635305994"
    ```
    ```powershell
    curl -L -o tools/sheet.csv "https://docs.google.com/spreadsheets/d/15guvRV5h9kD1iTyoIjDbPaBDDe0OaiqNeV15ILx_3_E/export?format=csv&gid=2096007933"
    ```
- Claude Code의 미리보기 설정(`연구학교코딩\.claude\launch.json`): `{"name":"sueopjaryo","runtimeExecutable":"node","runtimeArgs":["sueopjaryo/dev/devserver.js","3002"],"port":3002}`

## 3. 파일 구조
| 파일 | 역할 |
|---|---|
| `index.html` · `style.css` · `app.js` | 화면. `app.js` 맨 위 `APP_VERSION`, `GAS_URL_DEPLOYED` |
| `core.js` | **앱과 GAS가 함께 쓰는** 표⇄목록 변환·편집 동작(`SJ.applyOp`) |
| `gas_main.js` | GAS 서버 코드 |
| `apps_script.gs` | **자동 생성**: `node tools/build_gs.js` (= core.js + gas_main.js). GAS 편집기에 붙여넣는 파일 |
| `manifest.json` · `sw.js` · `images/` | 홈 화면 설치·안드로이드 공유 버튼(→ 미분류) |
| `dev/` | 개발 서버, 시험(`test_core.js` 18개, `test_gas.js` 14개) |
| `tools/` | 처음 시트 정리할 때 쓴 스크립트(gen2·tocsv·xl2json). 지금은 참고용 |

## 4. 고친 뒤 올리는 순서 (꼭 지키기)
1. **버전 올리기:** `app.js`의 `APP_VERSION`, `index.html`의 `?v=숫자`(3곳)와 `v.숫자` 뱃지를 모두 올립니다.
2. 시험
   ```powershell
   node dev/test_core.js
   ```
   그리고 `node dev/devserver.js`로 화면을 확인합니다.
3. commit → push. Pages 반영은 1~2분 걸립니다.
4. **GAS를 고쳤다면**
   1. `node tools/build_gs.js`로 `apps_script.gs`를 만듭니다.
   2. GAS 편집기 `Code.gs`를 통째로 교체하고 저장합니다.
   3. **배포 관리 → 연필 → 새 버전 → 배포**를 합니다. "새 배포"로 하면 주소가 바뀌니 쓰지 않습니다.
   - Claude가 할 때: 내장 브라우저에 사용자가 구글 로그인 → 편집기에서 `monaco.editor.getModels()[0].setValue(GitHub raw의 커밋 SHA 주소 내용)` → Ctrl+S → 배포 관리. 권한 허용 화면은 사용자가 누릅니다.
5. 사용자 습관: push·배포·질문을 기다릴 때마다 **beep 알림**을 울립니다(PowerShell `[console]::beep(880,200);[console]::beep(1175,300)`).

## 5. 안전장치 (건드리지 말 것)
- 쓰기는 **버전(ver) 확인**을 거칩니다. 앱을 연 뒤 시트를 직접 고쳤으면 서버가 거절하고 새로 보냅니다(덮어쓰기 방지).
- 쓰기 직전 내용은 `수업자료_백업` 탭에 남깁니다. A~G열 밖은 건드리지 않습니다.
- 영상 길이는 YouTube 서비스가 꺼져 있으면 **아무것도 쓰지 않습니다**(예전에 "-"로 덮일 뻔한 문제 방지).
- 진도표 탭은 읽기만 합니다.
- 기존 자료를 바꾸거나 지워야 하면 **먼저 사용자에게 묻기**.

## 6. 현재 화면·기능 (v.6)
- 위: 로고(62px)·제목(36px)·🔍(누르면 펼침)·[자료 추가]·⚙ 설정·구글시트 바로가기. 크기는 일해용!과 같음.
- 대주제 아이콘 한 줄(지구와 우주·생물과 몸·물질과 에너지·놀이·활동·수업 도구) + 미분류 + [편집](PC만, 움직이는 효과 없음).
- 왼쪽 소주제(휴대폰은 가로 칩) · 가운데 자료 목록(썸네일+영상 길이+안 잘리는 제목+관련 단원).
- 썸네일·제목을 누르면 **창만 열림**. 창 안의 ▶를 눌러야 재생(v.6).
- 자료 추가: 링크 → 제목·영상 길이 자동, 중복 경고, 추천 칩, **대주제·소주제 드롭다운**(맨 아래 "+ 새로 만들기", v.5).
- 관련 단원: 추가·수정 창에서 **진도표 과목→단원→학습주제로 골라 붙이기**(v.7), 자동으로 찾기, ✕로 빼기. 과목 목록은 진도표 B열 그대로. 목록은 GAS를 거치지 않고 공개 시트를 `gviz/tq?tqx=responseHandler:` JSONP로 직접 읽음(v.8) — **GAS 배포·구글 로그인 없이 되는 방법이라, 읽기만 하는 기능은 이 방식을 먼저 고려**
- 썸네일 못 불러오면 "썸네일 없음"만 표시.
- **일해용! 진도표 위 개념아이콘**이 이 앱의 수업자료 탭·아이콘 설정을 읽음 → 여기서 대주제 이름·아이콘을 바꾸면 일해용!에도 반영(일해용은 5분 캐시).

## 7. 자료 현황 (2026-12-01)
- 256개 = 처음 정리 190 + `6과학자료.xlsx` 38 + 진도표 H·I열 링크 28
- 유튜브에서 사라진 영상 3개(마션 줄거리·깨진 유리창·과자봉지 비행기)는 길이 칸 "-". "과자봉지 비행기"는 같은 내용의 "비행기과자"가 새로 들어와 지워도 됨 — **사용자 판단 대기**
- 제목 미확인 1개: `CAWwmO3pYY4`("세포 관찰 참고 영상")

## 8. 사용자와 일하는 방식 (중요)
- 방향을 여러 번 바꾸며 다듬는 편 → 큰 변경은 **목업(화면)으로 먼저 보여주고** 확인받기.
- 과한 UI(호버 버튼, 흔들림 애니메이션)는 싫어함. 단순하게.
- 분류(대주제·소주제) 정리는 Claude 재량에 맡겨 둠. 대주제는 10개 이내(지금 5개, 다른 과목 추가 대비).
- 나만 쓰는 앱 · 비밀번호 없음(주소 아는 사람은 수정 가능하다는 점은 안내함).

## 9. 남은 일 / 아이디어
- 사라진 영상 3개 정리(사용자 판단)
- Gemini로 주제 추천·관련 단원 판단 고도화(선택, 지금은 키워드 방식)
- 진도표 H·I열처럼 다른 곳에 흩어진 링크가 생기면 같은 방식으로 가져오기
