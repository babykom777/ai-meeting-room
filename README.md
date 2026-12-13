# AI 회의실 (ai-meeting-room)

구글 시트를 공용 메모장(DB)으로 쓰는 **멀티 AI 회의실** 웹 화면입니다. 이 파일 하나(`index.html`)로 동작하며, 서버도 빌드도 필요 없습니다.

- 화면: 순수 HTML/CSS/JS 1개 파일 (외부 라이브러리 0개)
- 백엔드: Google Sheets + Apps Script 웹 앱 (`/exec`)
- 테마: 기기(OS)의 라이트/다크 설정을 자동으로 따름 (설정에서 자동/라이트/다크 수동 선택 가능)

## 주소

- 배포 주소(예정): https://babykom777.github.io/ai-meeting-room/
- 연결된 웹 앱:
  `https://script.google.com/macros/s/AKfycbzlbrX9W0SfhPUl8IWY2LOqZmnQ7xi_AsNTx6kJjvqwQ6DID4oPNzMa0l4g6ecdxOkHqA/exec`
- 시트: `[피클용] AI 회의실 DB (안건·질문·답변)`
  `https://docs.google.com/spreadsheets/d/1U3exx342FF0yYJYUL-Sep01VvtaipxVxmGB4AeGa3nk/edit`

화면 오른쪽 위 **⚙ 설정**에서 다른 `/exec` 주소로 바꿀 수 있습니다. 값은 그 브라우저의 `localStorage`에만 저장됩니다.

## 화면 구성

- **안건 목록**: 안건 카드(제목·유형·상태·생성일시), 최근 질문의 답변 진행률, AI 아바타, `[입장]`
- **회의실(안건 상세)**: 뒤로가기, 안건 정보, 질문 입력 폼, 질문별 스레드와 AI별 답변 카드
- **새 안건**: 제목 + 유형(`자유토론`·`일반회의`·`의사결정`) → `addAgenda`
- **질문 보내기**: `addQuestion` 전송 후 자동 새로고침
- 답변이 없으면 `AI 답변 대기 중...` 표시, 새로고침 시각은 헤더의 연결 상태에 표시
- 주소 끝에 `#/agenda/AG-001`을 붙이면 그 안건으로 바로 열립니다.

## API 규격

`GET {exec}` → JSON

```json
{ "ok": true,
  "agendas":   [{ "안건ID": "AG-001", "제목": "...", "유형": "자유토론", "상태": "진행중", "생성일시": "2026-12-13 08:10" }],
  "questions": [{ "질문ID": "Q-001", "안건ID": "AG-001", "질문내용": "...", "작성일시": "2026-12-13 08:12" }],
  "answers":   [{ "답변ID": "A-001", "질문ID": "Q-001", "AI이름": "제미나이", "상태": "완료", "답변내용": "...", "답변일시": "2026-12-13 08:12" }] }
```

`POST {exec}` — CORS preflight를 피하려고 `Content-Type: text/plain;charset=utf-8`로 JSON 문자열을 보냅니다.

```json
{ "action": "addAgenda", "title": "12월 자산 배분 점검", "type": "자유토론" }
{ "action": "addQuestion", "agendaId": "AG-001", "content": "2027년 나스닥 전망 어떻게 봐?" }
```

### 알아둘 점

- Apps Script 웹 앱은 **액세스 권한: 모든 사용자**로 배포되어야 브라우저에서 읽을 수 있습니다.
- 새로 만든 행의 시각은 시트에서 날짜 값이 되어 `2026-12-13T08:42:00.000Z` 같은 ISO 문자열로 돌아옵니다. 화면은 이 값을 **시트에 적힌 벽시계 시각 그대로**(KST) 표시합니다. 시트 시간대가 `Etc/GMT`이기 때문이며, 시트 시간대를 `Asia/Seoul`로 바꿔도 표시는 같습니다.
- 답변은 시트 `답변` 탭에 AI들이 한 줄씩 추가하는 방식입니다(이 화면은 읽기만 함).

## GitHub Pages 배포

`gh` 로그인 토큰에는 **저장소 생성 권한이 없습니다**(`createRepository` 403). 그래서 저장소는 GitHub 웹에서 한 번 만들어야 합니다.

1. https://github.com/new → Repository name `ai-meeting-room`, **Public**, README 없이 생성
2. Pickle GitHub 앱에 이 저장소 접근 허용:
   https://github.com/apps/pickle/installations/new → `ai-meeting-room` 선택
3. 이 폴더에서 배포:

```bash
bash deploy.sh
```

`deploy.sh` 가 `index.html` 을 커밋·푸시하고 GitHub Pages를 켠 뒤, 배포 주소가 열리는지 확인합니다.

수동으로 하려면:

```bash
git clone https://github.com/babykom777/ai-meeting-room.git
cp index.html ai-meeting-room/index.html
cd ai-meeting-room && git add index.html && git commit -m "AI 회의실 웹 화면" && git push origin main
gh api -X POST repos/babykom777/ai-meeting-room/pages -f 'source[branch]=main' -f 'source[path]=/'
```
