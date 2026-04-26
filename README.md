# 시사경제용어 — 법적 고지 페이지

GitHub Pages 로 호스팅하는 정적 약관/개인정보처리방침 페이지.

## 배포 방법

### Option A: 이 repo 의 `docs/` 폴더 그대로 사용

1. 이 프로젝트를 GitHub 에 push
2. GitHub repo → **Settings → Pages**
3. Source: **Deploy from a branch** → Branch: **main** / Folder: **/docs**
4. Save → 1~2분 후 다음 URL 활성화:
   ```
   https://<username>.github.io/<repo-name>/
   ```
5. 약관 URL: `https://<username>.github.io/<repo-name>/terms.html`
6. 개인정보 URL: `https://<username>.github.io/<repo-name>/privacy.html`

### Option B: 별도 repo

1. 새 repo (예: `economic-terms-legal`) 생성
2. 이 `docs/` 안의 4개 파일 (`index.html`, `terms.html`, `privacy.html`, `style.css`) 복사
3. GitHub Pages 활성화 → Branch: main / Folder: / (root)

## 스토어 등록 시 사용

| 스토어 | 항목 | URL |
|---|---|---|
| App Store Connect | App Privacy → Privacy Policy URL | `.../privacy.html` |
| Play Console | 데이터 안전 → Privacy policy URL | `.../privacy.html` |
| Play Console | 앱 정보 → Marketing URL (선택) | `.../index.html` |
| Play Console | 앱 정보 → Support URL (필수) | `mailto:hanjoon_app@gmail.com` 또는 `.../index.html` |

## 갱신 시

`terms.html` / `privacy.html` 수정 → push → GitHub Pages 자동 재배포 (~1분).
앱 내 `_termsOfServiceText` / `_privacyPolicyText` 상수도 동시 갱신해서 in-app 시트와 일치 유지.
