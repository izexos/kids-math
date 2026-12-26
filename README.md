# 어린이 연산 놀이터

설치나 서버 없이 브라우저에서 바로 열리는 어린이 수학 게임 모음입니다. 모두 정적 HTML 한 장이라 빌드 과정이 없습니다.

| 폴더 | 내용 |
|---|---|
| `_redirects` | `/` 접속 시 `/balloon/` 으로 이동 |
| `balloon/` | 뛰어세기 풍선 터트리기 (10 만들기, 곱셈구구, 두더지 포함) |
| `balloon/frac/` | 분수·소수 마스터 (고학년: 분수 크기 비교, 덧셈·뺄셈, 소수 비교) |
| `balloon/k/` | 5세 연산 커리큘럼 (로고 옆 K 연산 버튼), `k/1/`은 1단계, `k/2/`는 2단계 수 개념 게임 |
| `mole/` | 두더지 곱셈 (2학년 곱셈) |
| `balloon/_headers` | 보안 헤더 (Cloudflare Pages / Netlify 에서 적용) |

## 배포 (Cloudflare Pages, 무료)
1. Cloudflare 무료 계정 만들기 (2단계 인증 켜기)
2. Workers & Pages → Create → Pages → **Connect to Git** → 이 저장소 선택
3. 설정: Framework preset `None`, Build command **비움**, Build output directory `/`
4. Save and Deploy → `https://이름.pages.dev` 주소가 생김
5. 이후 `main` 브랜치에 저장(push)하면 1~2분 안에 자동 배포. 다른 브랜치는 미리보기 주소가 따로 생김

## 개인정보 / 보안
- 서버로 보내는 데이터가 없습니다. 점수는 기기의 `localStorage` 에만 저장됩니다.
- `_headers` 의 CSP 가 외부 접속을 글꼴(Google Fonts, 두더지 게임)로만 제한합니다.
- 비밀키·토큰을 이 저장소에 넣지 마세요.
