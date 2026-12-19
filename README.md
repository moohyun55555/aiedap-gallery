# AIEDAP 호남권역 교류 간담회 사례 나눔 발표 페이지

- 발표 화면: https://moohyun55555.github.io/aiedap-gallery/
- 휴대폰 입력 화면: https://moohyun55555.github.io/aiedap-gallery/#write (발표 화면의 QR로 연결)

## 구성

| 파일 | 내용 |
|---|---|
| `index.html` | 발표 화면과 휴대폰 입력 화면 (한 파일) |
| `img/` | 간담회 사진 (얼굴 블러 처리) |
| `lib/qrcode.js` | QR 만들기 (qrcode-generator 1.4.4, MIT) |
| `lib/xlsx.mini.min.js` | 엑셀 저장 (SheetJS 0.18.5, Apache-2.0, `lib/xlsx-LICENSE.txt`) |
| `firestore.rules` | Firebase 보안 규칙 (콘솔에 적용한 것과 같음) |

## 데이터

Firebase 프로젝트 `aiedap-honam-gallery`(Firestore, 서울)에 저장합니다.

- `cards`: 한 줄 수업 카드
- `wishes`: AIEDAP에게 바란다
- `examples/main`: 2부 예시 카드 글
- `live/state`: 휴대폰 화면 자동 전환

참여자는 로그인 없이 쓰고, 숨기기·지우기·예시 카드 입력은 발표자 Google 계정으로 로그인했을 때만 됩니다.
