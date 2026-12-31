# 선뚜리 리크루팅

연세대학교 선뚜리(SDR)의 9기 리크루팅을 위한 단일 정적 페이지입니다. 기존 홈페이지의 메인 화면을 바탕으로 구성했으며, HTML/CSS만 사용합니다.

## 로컬 개발

```sh
python3 -m http.server 8080
```

## 수정 안내

- `index.html`에서 소개 문구, 리크루팅 안내 및 지원 링크를 수정합니다.
- ‘지금 바로 지원하세요!’ 버튼은 지원 안내 영역(`#apply`)으로 이동합니다. 지원서 URL이 확정되면 이 버튼과 하단 구글 폼 영역에 같은 링크를 적용하세요.
- 하단의 `#projects`, `#reviews`, `#form`에서 각 `.placeholder`를 공개용 내용으로 교체하세요.
- 메인 제목은 Paperlogy ExtraBold(800), 나머지 제목과 버튼은 Paperlogy Bold(700), 본문은 KoPubWorld Dotum Medium을 사용합니다. 웹폰트에는 현재 문구에 필요한 글자만 포함되어 있어 새 글자가 빠지면 원본에서 해당 웹폰트를 다시 생성하세요. [Paperlogy 라이선스](assets/fonts/Paperlogy-OFL.txt)
- 캐릭터 이미지는 기존 홈페이지 원본을 WebP로 최적화한 파일입니다.

## Vercel 배포

별도의 빌드나 설치가 필요하지 않습니다. Vercel Git 연동 시 Framework Preset은 Other, Root Directory는 저장소 루트로 설정합니다.

```sh
vercel
```

변경 사항은 별도 브랜치에서 PR을 열고 Vercel Preview로 검토합니다.

커스텀 도메인 `sdryonsei.org`는 Vercel 프로젝트에서 설정합니다. Google Workspace의 메일 관련 DNS 레코드는 유지하세요.

기존 홈페이지: https://sdrwebsite2.firebaseapp.com/
