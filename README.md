# 바닐라 학습 트래커 (GitHub Pages 배포 패키지 · v13.1)

이 폴더는 **GitHub Pages**에 그대로 올려 고정 URL로 사용할 수 있도록 구성한 정적 배포 패키지입니다.

## 포함된 파일
- `index.html` — 트래커 본체 (GitHub Pages용 소문자 파일명, 개인 Apps Script URL·시트 ID 제거됨)
- `.nojekyll` — Jekyll 빌드 비활성화 (정적 파일 그대로 서빙)
- `.gitignore` — 로컬 비밀/임시 파일 업로드 방지
- `data/morning-latest.json` — 당일 아침루틴 데이터 (현재 `2026-12-31` 패키지)
- `data/2026-12-31.json` — 날짜별 아카이브 백업

> **오프라인 단독 열기 지원**: `index.html`을 PC/폰에서 `file://`로 바로 열어도 인라인 기본 데이터가 그대로 동작합니다. `http://` 또는 `https://`(GitHub Pages)에서는 `data/morning-latest.json`이 있으면 자동으로 최신 세트를 읽어옵니다.

## GitHub Pages 배포 방법 (최초 1회)
1. GitHub에서 새 저장소(Repository)를 만듭니다. (예: `banilra-tracker`)
2. 이 폴더 안의 파일 전부(`index.html`, `.nojekyll`, `.gitignore`, `README.md`, `data/` 폴더)를 저장소 루트에 업로드합니다.
   - 반드시 파일명이 대문자 `Index.html`이 아닌 소문자 **`index.html`**이어야 합니다.
3. 저장소 상단 **Settings → Pages**로 이동합니다.
4. **Build and deployment**에서:
   - Source: `Deploy from a branch`
   - Branch: `main` / `/ (root)` 선택 → **Save**
5. 1~2분 후 `https://<깃허브아이디>.github.io/<저장소이름>/` 주소가 생성됩니다.

## 매일 아침루틴만 교체하는 방법
UI(`index.html`)를 다시 올릴 필요 없이 `data/morning-latest.json` 파일만 당일 JSON으로 교체(커밋)하면, GitHub Pages 접속 시 최신 날짜 세트가 자동으로 반영됩니다. (날짜별 백업이 필요하면 `data/YYYY-MM-DD.json`으로도 함께 저장하세요.)

## 보안·동기화 설정 안내
- 공개 저장소 노출을 막기 위해 **개인 Google Apps Script 웹 앱 URL**과 **Google Sheets ID**는 `index.html`에서 제거했습니다.
- 클라우드 동기화를 쓰려면 배포된 페이지의 **전체 기능 → 설정·동기화** 화면에서 본인의 Google Apps Script 웹 앱 URL(`https://script.google.com/macros/s/.../exec`)을 직접 입력하세요. 입력값은 기기의 `localStorage`에만 저장됩니다.
- MP3 오디오 파일은 저장소 용량 절약 및 비공개 관리를 위해 base64로 포함하지 않았으며, Google Drive 스트리밍/열기 링크로 연결됩니다.
