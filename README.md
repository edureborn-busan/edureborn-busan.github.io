# 에듀리본 Edu Reborn 웹사이트

부산의 청년과 함께하는 교육 사회적 기업, 에듀리본의 공식 웹사이트입니다.

## 구조
- `index.html` : 사이트 전체 (글꼴은 파일 안에 포함)
- `assets/photos/` : 행사 사진 (참여자 얼굴은 그림으로 가림 처리)
- `assets/favicon.svg`, `assets/apple-touch-icon.png`, `assets/og.png` : 아이콘·공유 이미지

## 내용 수정
- 프로그램 설명과 지난 행사: `index.html` 안의 `const PROGRAMS = {` 부분
- 새 행사 사진: `assets/photos/`에 올린 뒤 해당 행사의 `photos` 배열에 경로 추가
- 준비 중 프로그램을 공개할 때: 해당 항목의 `status`를 지우고 `events`에 행사 추가

## 배포
GitHub Pages (main 브랜치 / 루트)
