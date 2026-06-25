# 유광명 · 개인 웹사이트

AI와 바이브코딩을 좋아하는 인천대학교 학생 유광명의 개인 소개 웹사이트입니다.
순수 HTML / CSS / JavaScript로 제작되었으며, GitHub Pages로 배포합니다.

🔗 **배포 주소**: https://sguys99.github.io/inu-lecture-resume

## 주요 기능

- 모던하고 심플한 단일 페이지 디자인
- 라이트 / 다크 모드 토글 (설정은 브라우저에 저장)
- 스크롤 시 섹션 페이드인 애니메이션
- 이메일 · GitHub 아이콘 버튼
- 모바일 / 데스크톱 반응형

## 파일 구성

```
inu-lecture-resume/
├── index.html      # 페이지 마크업
├── css/style.css   # 스타일 + 라이트/다크 테마
└── js/main.js      # 테마 토글 + 스크롤 애니메이션
```

## 로컬에서 미리보기

저장소 폴더에서 간단한 정적 서버를 실행합니다.

```bash
python3 -m http.server 8000
```

브라우저에서 http://localhost:8000 접속.

## GitHub Pages 배포

1. 변경 사항을 `main` 브랜치에 커밋 & 푸시
2. GitHub 저장소 → **Settings** → **Pages**
3. **Source**에서 `main` 브랜치 / `(root)` 선택 후 저장
4. 몇 분 후 https://sguys99.github.io/inu-lecture-resume 에서 확인
