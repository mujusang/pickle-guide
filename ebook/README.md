# 여섯 도구를 하나로 — 무료 부록 신청 페이지

『AI 에이전트로 마케팅 최적화』(크몽) 독자를 위한 무료 부록 7쪽 PDF를 메일로 보내 주는 신청 페이지입니다.
유튜브 고정댓글·설명란, 인스타 프로필, 블로그에서 이 한 곳으로 모읍니다.

- 페이지: https://mujusang.github.io/pickle-guide/ebook/
- 파일: `index.html` 단일 문서(외부 라이브러리는 구글 폰트 하나), 표지 이미지 `assets/og-cover.png`(공유 미리보기용 1200×630)
- 만든 날: 2026-11-27 · 박종익

## 구성

1. 부록 받기 폼 — 이름(선택)·이메일·동의 체크. 제출하면 구글 시트에 한 줄 기록되고 메일이 나갑니다.
2. 일곱 쪽에 담은 것 — 표지와 목차 6줄
3. 왜 이 부록인가 / 자주 묻는 것
4. 개인정보 수집·이용 안내(목적·보유 기간·거부 방법)

## 연결된 것

| 항목 | 값 |
|---|---|
| 부록 PDF (드라이브) | https://drive.google.com/file/d/16jYt5cGYtV1STu6lPQgkVEY037cf61Ir/view?usp=sharing |
| 신청자 시트 | https://docs.google.com/spreadsheets/d/1IfZilFZT6fqhg-990IhDYhe1LSyQrrK0JYod0v4rmjc/edit |
| 자동발송 웹 앱(`/exec`) | 아직 없음 — Apps Script 웹 앱 배포 뒤 `CONFIG.endpoint`에 넣습니다 |

## 설정 세 줄

`index.html` 맨 위 `<script>` 안 `CONFIG`만 고치면 됩니다.

- `endpoint` — Apps Script 웹 앱 `/exec` 주소. `PUT_`으로 시작하면 미리보기 모드(서버로 보내지 않고 성공 화면만)로 동작합니다.
- `pdfUrl` — 드라이브 공유 링크(이미 입력됨). 성공 화면과 '바로 내려받기' 버튼에 쓰입니다.
- `bookSearch` — 본책 안내 문구.

## 남은 순서

1. 신청자 시트 → 확장 프로그램 → Apps Script 에 자동발송 코드(`Code.gs`) 붙여넣기
2. 배포 → 새 배포 → 웹 앱, 실행 계정 '나' / 액세스 '모든 사용자'
3. 나온 `/exec` 주소를 이 페이지 `CONFIG.endpoint`에 넣고 다시 커밋
4. 테스트 제출 2회 — 시트에 행이 하나만 늘고 메일이 한 통 오는지 확인
5. 유튜브 고정댓글·설명란 첫 줄에 이 주소 게시 (`?src=yt-ep12` 처럼 유입경로를 붙이면 영상별로 집계됩니다)
