# 커밋 메시지 규칙
1. 제목과 본문을 한 줄 띄워 분리해 주세요.
2. 본문은 50자마다 줄을 바꿔주세요.
3. 본문은 **어떻게 변경했는지** 보다 **무엇을 변경했는지**, **왜 변경했는지** 에 맞추어 작성하세요.
```
new: 구글 소셜 로그인
- 파이어베이스를 이용한 구글 소셜 로그인 기능 구현
```
# 커밋 Tag
⭐ new : 새로운 기능을 추가 한 경우

⭐ improve : 기존 기능을 수정 한 경우, 요구 사항이 변경되어 수정된 경우에도 improve 타입으로 한다.

⭐ fix : 기능상 버그 픽스를 했을 경우

⭐ docs : 문서(주석)의 추가/수정의 경우, 직접적인 코드의 변화 없이 순수하게 문서(주석)만 추가/수정했을 경우

⭐ style : UI를 추가/변경 하거나 스타일 관련 작업을 했을 경우

⭐ refactor : 기능의 변화가 아닌 코드를 리팩토링했을 경우, 코드 리뷰 등으로 로직(기능)의 변화 없이 단순 함수 내부에서만 사용하는 이름을 변경하였거나, 코드 pretty 등을 적용했을 경우

⭐ chore : 기능/테스트 코드, 문서, 스타일, 리팩토링을 제외한, 배포, 빌드 등과 같이 프로젝트의 기타 작업들에 대해 추가/수정했을 경우, lint 등의 적용으로 코드 스타일을 수정 했을 때도 chore 사용
# 브랜치 종류
🌙 main : main -> 프로덕션 스냅샷, 가장 최신의 배포된 버전

🌙 dev : dev -> 릴리즈 계획에 따라서 Github에서 기본 브랜치로 지정

🌙 feature : feature/이슈번호-이름 (feature/1-branch-name) -> dev에 병합

# Git Flow
🌞 git pull upstream dev, git push origin dev로 항상 최신화된 상태에서 기능개발하기

네이밍: feature/이슈번호-이름
```
[결제페이지] => feature/1-payment-page

[게시판 글쓰기] => feature/2-write-board
```
<img width="1303" alt="34" src="https://user-images.githubusercontent.com/73890790/138645148-8674a736-ef72-474e-823c-f08a5ca4e980.png">

## 🌞 예외사항 대응하기 - feature에서 기능 개발 이후, develop 브랜치에 병합할 때, 충돌 발생

### develop을 feature 브랜치에 병합한 이후, 충돌 사항을 해결하기 - 페어 체크!
![12](https://user-images.githubusercontent.com/73890790/138645170-aa374323-a355-4163-a358-167505fbcb12.png)

### 충돌을 수정완료 한 뒤에는 다시 feature 브랜치를 develop 브랜치에 병합하면 완료된다.
![23](https://user-images.githubusercontent.com/73890790/138645173-4dae0992-265b-490c-8e0f-4eb85e81c237.png)

# PR 형식

- PR 제목 예시: `[Client] / #88 / title`
- PR 본문 예시: PR 템플릿이 적용되어 있습니다.
```
### PR 타입(하나 이상의 PR 타입을 선택해주세요)
-[] 기능 추가
-[] 기능 삭제
-[] 버그 수정
-[] 의존성, 환경 변수, 빌드 관련 코드 업데이트

### 반영 브랜치
feature/#-login -> dev

### 변경 사항
로그인 시, 구글 소셜 로그인 기능을 추가했습니다.

### 테스트 결과
베이스 브랜치에 포함되기 위한 코드는 모두 정상적으로 동작해야 합니다. 결과물에 대한 스크린샷, GIF, 혹은 라이브 데모가 가능하도록 샘플API를 첨부할 수도 있습니다.
```

# Issue 형식
참고 : https://github.com/codestates/Reciper-client/issues

👑 Dev Log : 회고

👑 Common Components : 공통 컴포넌트 개발

👑 Modules : 공통 모듈 개발

👑 Error Handling : 에러 핸들링

👑 Complete : 완료된 사항

👑 Advanced : Advanced 구현 사항

👑 Bare Minimum : Bare Minimum 구현 사항

👑 Client : 클라이언트 그룹

👑 Server : 서버 그룹

👑 KPT : KPT 회고

👑 E:1h : 작업 예상시간 1시간

👑 E:2h : 작업 예상시간 2시간

👑 E:3h : 작업 예상시간 3시간

👑 C:1h : 작업 완료시간 1시간

👑 C:2h : 작업 완료시간 2시간

👑 C:3h : 작업 완료시간 3시간

## Issue 제목 예시: [그룹][작업페이지] / 제목 

```
[Client][❗️Error Handling] [Workspace] kanban, calendar 화면 전환 시 깜빡거리는 문제
[Client] [Calendar] - 수정, 삭제 Socket 연결
[Client] [Profile] - Profile Edit input tag width 수정
```

# node & npm 버전 통일
- node
    - 15.14.0
- npm
    - 7.19.1

# 시간 규칙
⏳ **am 09:00**

⏳ a**m 11:00** 회의 진행, 금일 해야할 일들을 이슈카드에 작성

⏳ **pm 12:00** 점심시간(~13:00)

⏳ **pm 06:00** 저녁시간(~7:00)

⏳ **pm 09:00** 금일 코드 리뷰 + (월,목) KPT 팀회고 작성

⏳ **pm 10:00** 금일 개인 회고록, Dev Log 작성

⏳ **am 01:00** 이후로 코딩을 하지 않는다(건강 챙기기!)

# Lint 규칙 - 추후 수정
📍 Code quality rules (.eslintrc.json)
```

```
📍 Formatting rules (.prettierrc.json)
```
{
  "printWidth": 120,
  "tabWidth": 2,
  "useTabs": false,
  "semi": true,
  "singleQuote": true,
  "trailingComma": "all",
  "bracketSpacing": true,
  "arrowParens": "avoid",
  "endOfLine": "auto"
}
```