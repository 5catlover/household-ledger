# 우리집 가계부 — GitHub + Firebase 배포 가이드

이 앱은 `index.html` 하나로 동작하는 정적 웹앱이에요. 데이터는 Firebase(Firestore)에 저장돼서
PC와 모바일 어디서 열어도 실시간으로 동기화돼요.

## 1. Firebase 프로젝트 만들기 (무료)

1. https://console.firebase.google.com 접속 → 로그인 → **프로젝트 추가**
2. 프로젝트 이름 아무거나 입력 (예: `my-household-ledger`) → 계속 진행 → 애널리틱스는 꺼도 됨
3. 왼쪽 메뉴 **빌드 → Firestore Database** → **데이터베이스 만들기**
   - 위치는 `asia-northeast3 (서울)` 추천
   - 보안 규칙은 일단 **테스트 모드**로 시작 (아래 3번에서 다시 손볼 거예요)
4. 왼쪽 메뉴 **프로젝트 설정(톱니바퀴) → 일반** 탭 → 아래로 스크롤 → **내 앱** → **웹 앱 추가(`</>`  아이콘)**
5. 앱 닉네임 입력 (호스팅 체크는 안 해도 됨) → 앱 등록
6. 화면에 나오는 `firebaseConfig` 객체를 통째로 복사

```js
const firebaseConfig = {
  apiKey: "AIza...",
  authDomain: "my-household-ledger.firebaseapp.com",
  projectId: "my-household-ledger",
  storageBucket: "my-household-ledger.appspot.com",
  messagingSenderId: "...",
  appId: "..."
};
```

## 2. index.html에 설정값 붙여넣기

`index.html` 파일을 열어서 `firebaseConfig` 부분을 찾아 (검색: `YOUR_API_KEY`) 방금 복사한 값으로
전부 교체하세요.

## 3. Firestore 보안 규칙 설정 (중요)

기본 테스트 모드는 **누구나 읽고 쓸 수 있는 상태**라 30일 후 자동으로 잠겨요. 개인용으로 계속
쓰려면 Firestore → **규칙** 탭에서 아래처럼 바꿔주세요.

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /ledger/main {
      allow read, write: if request.resource.data.size() < 1000000;
    }
  }
}
```

> ⚠️ 이 규칙은 "URL/설정값을 아는 사람"이면 누구나 접근 가능한 수준의 보안이에요. 완전한 개인정보
> 보호가 필요하면 Firebase Authentication(이메일 로그인)을 추가하고 규칙을 `request.auth != null`
> 조건으로 바꾸는 걸 추천해요. 필요하면 이 부분도 도와드릴 수 있어요.

## 4. GitHub에 올리기

```bash
git init
git add index.html README.md
git commit -m "우리집 가계부 초기 배포"
git branch -M main
git remote add origin https://github.com/내계정/household-ledger.git
git push -u origin main
```

## 5. GitHub Pages 켜기

1. GitHub 저장소 → **Settings → Pages**
2. Source를 **Deploy from a branch** → Branch: `main` / `/ (root)` 선택 → Save
3. 몇 분 뒤 `https://내계정.github.io/household-ledger/` 로 접속 가능

이 주소를 PC 즐겨찾기, 모바일 홈 화면에 각각 추가해두면 앱처럼 쓸 수 있어요. 데이터는 Firebase에
있으니 어느 기기로 열어도 같은 기록이 실시간으로 보여요.

## 나중에 코드를 직접 고치고 싶다면

- 카테고리 항목: `index.html` 안 `const GROUPS = {...}` 부분
- 색상/디자인: `<style>` 안 `:root { ... }` CSS 변수
- 통계/그래프 로직: `renderSummary()`, `renderTopCategories()` 함수
