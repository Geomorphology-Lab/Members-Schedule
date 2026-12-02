# Members-Schedule

지형학 실험실 통합 시간표 (`index.html` 단일 파일).

- 주간 시간표 / 월간 일정표 (실제 날짜 연동, 토·일 포함, 공휴일 표시)
- 정규 수업은 학기 기간(`SEMESTER`, 2026-09-01 ~ 2026-12-21) 동안 매주 반복 표시
- 개인·연구실 전체 일정 등록 → 주간/월간 캘린더에 즉시 반영
- 공유 메모, 공통 공강 보기(일정 있는 시간은 어둡게, 공강은 흰색)

## 저장 방식
- claude.ai 아티팩트로 열면 공유 DB에 저장되어 구성원 모두에게 실시간 공유됩니다.
- GitHub Pages 등 일반 정적 호스팅에서는 각 브라우저(localStorage)에만 저장됩니다.

## 일반 웹사이트 배포 (GitHub Pages)
`main` 브랜치에 push 되면 `.github/workflows/pages.yml`이 자동으로 배포합니다.
(Settings → Pages → Source: **GitHub Actions**)

## 공유 저장 설정 (Firebase Firestore, 무료)
1. https://console.firebase.google.com 에서 프로젝트 만들기 (Google Analytics는 꺼도 됨)
2. 빌드 → **Firestore Database** → 데이터베이스 만들기 → 위치 `asia-northeast3 (서울)` → **프로덕션 모드**
3. Firestore → **규칙** 탭에 아래 내용 붙여넣고 게시
4. 프로젝트 설정(톱니바퀴) → 내 앱 → 웹 앱(`</>`) 추가 → 표시되는 `firebaseConfig` 값을
   `index.html`의 `FIREBASE_CONFIG`에 붙여넣기 (공개되어도 되는 값)

```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    match /{col}/{id} {
      allow read, delete: if col in ['events', 'memos', 'deadlines'];
      allow create, update: if col in ['events', 'memos', 'deadlines']
        && request.resource.data.id == id
        && request.resource.data.size() <= 15;
    }
  }
}
```
주의: 이 규칙은 사이트 주소를 아는 사람은 누구나 읽고 쓸 수 있습니다. 필요하면 나중에 구성원 Google 로그인으로 제한할 수 있습니다.
