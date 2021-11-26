
## KKAN-BU Members
 
|<img src="https://user-images.githubusercontent.com/73890790/138650710-6c3f94dc-b883-4fd8-9549-974fd03516df.png" width="150px" height="150px">|<img src="https://user-images.githubusercontent.com/73890790/138650730-b9158b37-97ce-4c68-bbce-5956d39f7cd1.png" width="150px" height="150px">|<img src="https://user-images.githubusercontent.com/73890790/138650737-3e995cc8-8537-42ae-ae40-2fbc2a67df9c.png" width="150px" height="150px">|  <img src="https://user-images.githubusercontent.com/73890790/138650747-979b110f-4431-48f4-91f1-0e7d9e4e630c.png" width="150px" height="150px">|
| ----| ---- | ---- | ---- |
|<div align="center">[김인태](https://github.com/scvd03)</div>|<div align="center">[김용건](https://github.com/yg-kim-korean)</div>|<div align="center">[정성준](https://github.com/jvn4dev)</div> | <div align="center">[임 훈](https://github.com/findmytrueself)</div>|

### 김인태(Team Leader)
- Position : Front-end
- Stack : 
<details>
<summary> Work </summary> 
<div markdown="1"> 

### Common 

- 
- 

### Client 

+ Contributions
  - 
  - 
  - 
  - 
  - 
  - 

### 
+ 
+ 
+ 

</div>
</details>

### 김용건
- Position : Back-end
- Stack : 
<details>
<summary> Work </summary> 
<div markdown="1"> 

### Common 

- 
- 

### Server 
+ Contributions
  - 
  - 
  - 
  - 
  - 
  - 
  - 

### DB 
+ 
+ 
+  

</div>
</details>

### 정성준
- Position : Front-end
- Stack : React,  React-router, React-Hooks, Redux, Redux-thunk , Emotion, framer-motion, Axios
<details>
<summary> Work </summary> 
<div markdown="1">

### Common

+ ### 와이어프레임
  - 원활한 기능구현을 위해 balsamiq 와이어프레임 툴을 활용하여 초기 프로젝트의 모습을 빠르게 구현하였습니다.
  - 이전 PM으로 일했을 때, 익숙했던 방식 덕분에 프로젝트 초기에 많은 리소스를 들이지않고 구현해볼 수 있었습니다.
+ ### 로그인, 회원가입 및 마이페이지
  - Google, Kakao API를 활용한 소셜 로그인 기능을 구현하였습니다.
  - React-Hook-Form 을 활용하여 보다 빠른 유효성 체크를 구현하였습니다.
  - 서버 통신 및 리덕스로 회원정보 수정 기능을 구현하였습니다.
  - React-Slick Slider를 통해 추후 광고, 이벤트 배너 등의 기능을 가진 이미지 슬라이더를 구현하였습니다.
+ ### 랜딩페이지
  - 반응형 페이지 → 브라우저를 렌더링하는 기기에 따라 세단계(`Mobile first` → `Tablet` → `Desktop`)로 구분하여 반응형을 구현하였습니다.
  - framer-motion을 활용하여 SVG 애니메이션을 추가하였습니다. (개인 발표 내용)
+ ### 컬렉션 기능
  - 맘에드는 문제집을 마이페이지 컬렉션에 저장할 수 있는 기능을 구현하였습니다.
  - 개별 상태를 통해 컬렉션에 이미 추가했다면 인터뷰 목록이 렌더링될 때 추가되어있는 표시를 해주고 그 상태에서 추가하면 컬렉션에서 삭제됩니다.
+ ### NotFound 페이지
  - URL의 엔드포인트로 잘못된 요청이 갔을 때 잘못된 요청 표시와 홈으로 다시 라우팅하는 버튼을 활용한 페이지를 추가하였습니다.
  - 해당 페이지가 없다면 사용자에게 더 나쁜 UX를 제공할 수 있습니다.
+ ### 시도했지만 아쉽게 적용하지 못한 것들🤦🏻‍♂️
  - **framer-motion의 drag를 통해 타이머를 괴롭혀서(흔들어서) 시간초 추가하기**
    1. 테스트를 진행 중 답변 시간이 부족하다면 시간을 더 달라고 시간에게 땡깡을 부린다는 기획으로 기능을 구현해봤지만 추후 UI의 공간 부족으로 인하여 사용 되지 못했습니다. 😭
        
        코드샌드박스: [jolly-dan-hhdjm](https://codesandbox.io/s/jolly-dan-hhdjm?file=/src/motionBox.jsx)
        
  - **서비스 도메인에 https 적용하기**
    1. AWS S3를 통하여 정적페이지 배포 후 CloudFront를 활용하여 도메인에 https를 적용하였습니다.
    2. 그러나 이후 해당 도메인에 Route53을 통하여 Freenom에서 무료로 구매한 도메인을 연결하려고 하였으나 계속해서 실패하였습니다.
    3. 계속된 실패로 처음엔 Freenom에서 구매한 `.ga`, `.tk` 등의 특정 국가 도메인에서 에러가 나는 것일 수 있다고 생각했으나, 이후 팀원분과의 회의를 통하여 초기 S3, CloudFront 에서 버킷 리전(동아시아, 서울)과 Route53 및 인증서 발급 때의 리전(버지니아)이 달라서 생기는 문제라는 것을 알게되었습니다. 다시 한번 감사드립니다. 🙏🏻
</div>
</details>




### 임 훈
- Position : Front-end
- Stack : React-Hooks, Redux, Emotion, AWS(S3,Route53,Certificate Manager,CodePipeline,CloudFront)
<details>
<summary> Work </summary> 
<div markdown="1">  

### Common 
+ ### 인터뷰 영상테스트 페이지
  - WebRTC API를 통해 녹화 기능
  - 페이지 레이아웃, 반응형 페이지
  - 카운트타이머 기능, 프로그레스바
  - 스크립트 모달
  - 결과창 로컬에 저장기능

+ ### 개발자 구직공고 페이지
  - 그리드 레이아웃, 반응형 페이지

+ ### 클라이언트 배포
  - CodePipeline, CloudFront를 이용하여 자동배포
  - S3, Route53, Certificate Manager를 이용하여 HTTPS배포
  - Manifest.json과 serviceWorker 설정을 통해 PWA 배포

</div>
</details>

