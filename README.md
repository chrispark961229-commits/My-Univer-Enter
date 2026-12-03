# MY 입시전략 v0.2
기존 저장소에 압축 내부 파일을 같은 경로로 덮어쓰기. 기존 브라우저 수동 입력은 유지됩니다.
1. Settings > Pages > Source: GitHub Actions.
2. .github/workflows/update.yml을 정확한 경로에 생성 (아이폰에서는 Add file > Create new file에서 경로 전체 입력). 기존 pages.yml은 삭제.
3. Actions > Update admissions > Run workflow. 매일 한국시간 09:17경 실행(지연 가능).
4. 자동 수집은 sources.json에 등록된 URL의 직접 PDF/ZIP 링크만 지원. 사이트의 JS 다운로드, 로그인, 차단은 자동 해결하지 않음. 전국 모음 ZIP 4개를 어디가에서 직접 받아 inbox 폴더에 올리면 분석 가능. GitHub 웹 업로드는 파일당 25MB 제한이므로 큰 ZIP은 압축 해제 후 PDF별 업로드 또는 PC Git 사용. 공개 저장소에는 재배포 권한 있는 자료만 올릴 것. 학생 개인정보 금지.
5. 새 대학 공식 공지 URL을 sources.json에 추가. kind는 시행계획/수시 모집요강/정시 모집요강 등 직접 지정. 자동 추출은 텍스트 및 키워드 기반이며 표 구조, OCR, AI 전형별 정규화 미지원. 추출 결과를 원문과 대조하고 기존 수동 전형 등록 기능으로 비교표 작성.
6. PC 테스트: pip install -r requirements.txt; python scripts/update.py; python -m http.server 8000.
초기 데이터는 전국 집계만 실제 확인됨. 개별 대학 PDF는 최초 수집 또는 직접 등록 필요. 자동 수집 실패 시 기존 자료 유지, 오류 표시. GitHub Actions의 실제 실행 및 배포는 미검증.
