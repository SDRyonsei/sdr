# 선뚜리 리크루팅

연세대학교 선뚜리(SDR)의 9기 리크루팅을 위한 단일 정적 페이지입니다. 기존 홈페이지의 메인 화면을 바탕으로 구성했으며, HTML/CSS만 사용합니다.

## 로컬 개발

```sh
python3 -m http.server 8080
```

## 수정 안내

- `index.html`에서 소개 문구, 리크루팅 안내 및 지원 링크를 수정합니다.
- ‘지금 바로 지원하세요!’ 버튼은 지원 안내 영역(`#apply`)으로 이동합니다. 지원서 URL이 확정되면 이 버튼의 `href`를 교체하세요.
- 기존 홈페이지의 HS산토끼체와 KoPubWorld Dotum Medium을 WOFF 부분집합으로 포함했습니다. 현재 문구와 ASCII, 주요 모집 관련 글자를 포함하며, 새로운 글자가 필요할 경우 기존 홈페이지의 원본 TTF로 부분집합을 다시 만들거나 전체 웹폰트를 사용하세요.
- 캐릭터 이미지는 기존 홈페이지 원본을 WebP로 최적화한 파일입니다.

## Vercel 배포

별도의 빌드나 설치가 필요하지 않습니다. Vercel Git 연동 시 Framework Preset은 Other, Root Directory는 저장소 루트로 설정합니다.

```sh
vercel
```

변경 사항은 별도 브랜치에서 PR을 열고 Vercel Preview로 검토합니다.

커스텀 도메인 `sdryonsei.org`는 Vercel 프로젝트에서 설정합니다. Google Workspace의 메일 관련 DNS 레코드는 유지하세요.

기존 홈페이지: https://sdrwebsite2.firebaseapp.com/
