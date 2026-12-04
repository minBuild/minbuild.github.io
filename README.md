# minbuild.github.io

minBuild 앱들의 소개·지원·개인정보 처리방침 페이지. <https://minbuild.github.io>

**2026-12-03 이사:** 앱 페이지는 `https://play.lookjesus.com/<앱>/` 으로 옮겼다. 첫 화면과 `maldallija/`·`one-verse/`·`salary-meter/`·`snapshot-2003/`·`sudoku/`·`sweep/` 의 페이지는 같은 경로의 새 주소로 넘기기만 한다. 글은 새 주소 쪽 원본에서 고친다. 각 앱이 업데이트로 앱 안 링크와 스토어 주소를 새 주소로 바꾸면 이 레포에서 지운다. 그대로 두는 것: `app-ads.txt`(스토어 개발자 웹사이트가 바뀔 때까지), `google3d854a95dd89d006.html`.

**2026-12-04 multishort 이사:** multishort 페이지는 `https://multishort.lookjesus.com/` 으로 옮겼다(원본은 비공개 레포 `minBuild/multishort-app` 의 `site/`, Cloudflare Worker). `multishort/` 의 8개 페이지는 내용 없이 같은 경로의 새 주소로 넘기기만 한다(구글 OAuth 검증 데모 영상에 예전 주소가 나와서 남겨 둔다). 구글 검증이 끝나고 앱이 출시되면 폴더째 지운다. 틱톡 앱 링크 파일(`.well-known/apple-app-site-association`)도 새 도메인으로 옮겨서 여기서는 지웠다.

- `app-ads.txt` — AdMob 광고 판매자 확인용. 사이트 맨 위(루트)에 있어야 한다.
- `maldallija/` — 말달리자 - 택시미터기 (영어 이름 Flag Drop). 한국어는 `maldallija/`, 영어는 `maldallija/en/`에 소개·지원·개인정보 처리방침이 있다. App Store Connect는 한국어 현지화에 한국어 주소를, en-US 현지화에 영어 주소를 쓴다. 영어 페이지는 iOS와 Android를 함께 다룬다.
- `salary-meter/` — 월급미터기 (스토어 이름 내진짜시급은?, 영어 이름 Real Wage Meter). 한국어는 `salary-meter/`, 영어는 `salary-meter/en/`에 소개·지원·개인정보 처리방침이 있다. App Store Connect는 한국어 현지화에 한국어 주소를, en-US 현지화에 영어 주소를 쓴다. 앱의 개인정보 화면이 처리방침 주소를 글자로 적는다(ko는 한국어, en은 영어 주소).
- `multishort/` — multishort (숏폼 동시 업로드). 2026-12-04 에 `https://multishort.lookjesus.com/` 으로 옮겼고, 여기는 같은 경로의 새 주소로 넘기는 빈 페이지만 있다(한국어 `multishort/`, 영어 `multishort/en/`). 구글 검증이 끝나고 앱이 출시되면 지운다.
- `google3d854a95dd89d006.html` — Search Console 소유 확인 파일(구글 OAuth 승인된 도메인). 지우면 확인이 풀린다.
- `snapshot-2003/` — Snapshot 2003 - Y2K Digital Camera (코드명 3MP). 영어 소개·지원·개인정보 처리방침(한국어 요약 포함). 앱의 `Links.privacy`와 App Store Connect 지원 URL이 이 주소를 쓴다. 광고 판매자 확인은 루트 `app-ads.txt`(같은 퍼블리셔)를 그대로 쓴다.
- `one-verse/` — 한 구절 - 성경 (One Verse - BIBLE). 한국어는 `one-verse/`, 다른 언어는 `one-verse/en|es|ja/`에 소개·지원·개인정보 처리방침·이용약관이 있다. 앱의 약관·개인정보 링크(`lib/core/links.dart`)가 이 주소를 쓴다.
- `sweep/` — Sweep - 사진 스와이프 정리. 소개·지원·개인정보 처리방침·이용약관을 한 페이지에 한국어·English·日本語로 둔다. 앱의 링크(`SWEEP_DOCS_URL` + `/privacy`·`/terms`·`/support`)와 ASC 개인정보·지원 URL이 이 주소를 쓴다. 원본은 비공개 레포 `minBuild/sweep`의 `docs/*.md`.
- `sudoku/` — Sudoku JANG. 한국어는 `sudoku/`, 영어는 `sudoku/en/`에 소개·지원·개인정보 처리방침이 있다. 앱의 `privacyPolicyUrl`(`lib/services/legal_links.dart`)과 App Store Connect 개인정보·지원 URL이 이 주소를 쓴다. 광고 판매자 확인은 루트 `app-ads.txt`(같은 퍼블리셔 `pub-7432278320907197`)를 그대로 쓴다. 원본은 `minBuild/sudoku`의 `docs/privacy-policy.md`.
