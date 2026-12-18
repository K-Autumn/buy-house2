# 분당 집 사기 수첩

빌드가 필요 없는 정적 사이트. 폴더 그대로 버셀에 올리면 됨.

- `index.html` 화면
- `data.json` 자료 (오늘자 업데이트 때 이 파일만 바뀜)
- `vendor/` 지도 라이브러리(Leaflet 1.9.4)
- `vercel.json`, `robots.txt` 검색 엔진에 안 잡히게 하는 설정

## 올리는 법
1. 버셀에서 새 프로젝트를 만들고 이 폴더를 올림(프레임워크: Other, 빌드 명령 없음)
2. 공개 깃허브 저장소에는 올리지 말 것: 매수 규칙과 일정이 들어 있음. 비공개 저장소나 버셀 CLI(`vercel --prod`)를 씀
3. 주소는 아는 사람만 열 수 있지만 잠금은 아님. 잠그려면 버셀 프로젝트 설정의 Deployment Protection을 켬

## 갱신
`python3 calc/build_site.py` 로 `data.json` 을 다시 만든 뒤 같은 프로젝트에 다시 올림
