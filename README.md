# 영상 다운로더 (Instagram / YouTube)

Instagram, YouTube 등의 영상 링크를 붙여넣어 다운로드할 수 있는 순수 HTML/JS 페이지입니다.
서버 없이 정적 파일 하나로 동작하며, [cobalt](https://github.com/imputnet/cobalt) 호환 API 서버와 통신합니다.

## 사용 방법

1. `index.html`을 브라우저에서 엽니다 (더블클릭 또는 GitHub Pages로 배포).
2. "⚙️ API 서버 설정"에서 본인이 운영 중이거나 접근 권한이 있는 cobalt 인스턴스 주소를 입력합니다.
   (선택) 해당 인스턴스가 인증을 요구하면 Bearer 토큰도 입력합니다.
3. 다운로드할 영상 링크를 입력하고 "다운로드"를 누릅니다.
4. 성공하면 다운로드 링크가 표시됩니다.

## 중요 안내

- 이 페이지는 클라이언트 사이드에서만 동작하는 정적 파일이며, 실제 다운로드 처리는 사용자가 지정한 cobalt 호환 API 서버가 수행합니다.
- 공식 공개 인스턴스인 `api.cobalt.tools`는 정책상 Cloudflare Turnstile 인증을 통과해야 발급되는 토큰이 필요해, 이 페이지에서 바로 사용하기 어렵습니다.
- 본인이 직접 cobalt 인스턴스를 운영하려면 [공식 설치 가이드](https://github.com/imputnet/cobalt/blob/main/docs/run-an-instance.md)를 참고하세요.
- 서버 주소/토큰 값은 브라우저의 `localStorage`에만 저장되며 외부로 전송되지 않습니다.

## 로컬 실행

별도 빌드 과정 없이 `index.html` 파일을 브라우저로 열기만 하면 됩니다.
