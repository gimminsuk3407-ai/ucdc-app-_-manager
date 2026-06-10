# UCDC 일정·출석 관리 앱

설치 없이 브라우저에서 바로 열 수 있는 정적 웹앱입니다.

## 실행

`index.html` 파일을 브라우저로 열면 바로 사용할 수 있습니다.

## 저장 방식

- Firebase 설정을 넣기 전: 현재 브라우저에 저장
- Firebase 설정을 넣은 뒤: Firebase Realtime Database에 실시간 저장

## Firebase 연결 순서

1. Firebase Console에서 새 프로젝트를 만듭니다.
2. Realtime Database를 생성합니다.
3. 웹 앱을 추가해서 Firebase 설정값을 확인합니다.
4. 이 앱의 `Firebase` 탭에 설정값을 입력합니다.
5. `연결`을 누르면 명단, 출석 기록, 일정 데이터가 Realtime Database에 저장됩니다.

필요한 값:

- apiKey
- authDomain
- databaseURL
- projectId
- appId
- 저장 경로

권장 저장 경로:

```text
ucdc-2026
```

## Realtime Database 규칙 예시

처음 테스트할 때는 `firebase-database-rules.test.json`의 규칙을 사용할 수 있습니다.

단, 이 규칙은 테스트용입니다. 링크를 아는 사람이 데이터를 읽고 쓸 수 있으므로 실제 운영 전에는 로그인 기능이나 비밀번호 방식 같은 접근 제한을 추가하는 것이 좋습니다.

규칙 파일은 세 가지로 나눠두었습니다.

- `firebase-database-rules.test.json`: 가장 빠른 테스트용
- `firebase-database-rules.current-app.json`: 현재 앱 저장 구조를 유지하면서 로그인 사용자만 접근시키는 방식
- `firebase-database-rules.recommended-auth.json`: 실제 운영 권장 구조. 개인은 자기 기록만 쓰고, 운영진은 전체 수정 가능

## 용량 관리

React, Vite, npm 패키지를 사용하지 않았습니다. 앱 파일은 HTML/CSS/JS만으로 구성되어 있고, Firebase 모듈은 연결할 때만 공식 CDN에서 불러옵니다.
