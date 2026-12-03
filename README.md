# MY 입시전략 v0.1
공식 자료 수동 등록, 검색, 비교, 즐겨찾기, 일정/입결 표시, JSON 백업을 지원하는 정적 PWA입니다. 실제 입시 데이터는 포함하지 않습니다. AI PDF 분석, 자동 수집, 로그인, 동기화, APK는 미구현입니다.

## 실행
Python 환경에서 `python -m http.server 8000` 실행 후 http://localhost:8000 접속.
## GitHub Pages
새 저장소를 만들고 이 폴더 내부 파일 전체(숨김 .github 포함)를 main 브랜치에 push. Settings > Pages > Source > GitHub Actions 선택 후 Actions에서 Deploy PWA 실행. 배포 URL을 Safari에서 열고 공유 > 홈 화면에 추가.
## 주의
브라우저 로컬 저장소만 사용합니다. JSON 백업을 보관하세요. 공개 저장소에 학생 개인정보나 API 키를 넣지 마세요. 서비스워커 캐시 변경 시 CACHE 버전을 올리세요.
