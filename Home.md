# 커밋 컨벤션 
[Udacity Git Commit Message Style](https://udacity.github.io/git-styleguide/) 을 따름

- 구조   
```
타입: 제목

본문

꼬리말
```
- 타입
```
feat: 새로운 기능   

fix: 버그 수정   

docs: 문서 관련 수정   

style: 코드 변화 없이 세미콜론 누락 등의 수정   

refactor: 코드 리팩토링   

test: 코드 변화 없이, 테스트를 추가하거나 테스트를 리팩토링 
  
chore: 코드 변화 없이, 빌드 관련 및 패키지 관련 수정   
```
- 제목
```
50자 내로 작성

동사 단어로 작성을 시작하고 명령문으로 작성

마침표를 사용하지 않음
```
- 본문
```
생략 가능

설명이 필요한 경우에 작성

어떤 것을 커밋했는지, 왜 커밋했는지를 적음 (어떻게 수정했는지는 적지 않음)

제목과 본문 사이는 한 줄 띄어야함

72자를 넘으면 안됨
```
- 꼬리말
```
생략 가능

issue tracker ID를 적음
```


# Git Flow 브랜치 전략
Vincent Driessen의 [Git Flow 브랜치 전략](https://nvie.com/posts/a-successful-git-branching-model/)을 따름

![](https://img1.daumcdn.net/thumb/R1280x0/?scode=mtistory2&fname=https%3A%2F%2Fblog.kakaocdn.net%2Fdn%2Ftdola%2FbtrYqNitJHe%2FwicitrcFUIUszCJbIzoD71%2Fimg.png) 사진 출처 - [코딩애플](https://codingapple.com/)


- main : 배포 시 이용

- develop : 개발하는 브랜치

- Feature : 신기능을 개발하는 브랜치 
```
naming 컨벤션 : main, develop, release-*, or hotfix-* 을 제외한 모든 것

신기능 개발 후 develop 브랜치로 merge
```

- Release : 배포 전 준비하는 브랜치
```
naming 컨벤션 : release-*

현재 production release에 따라 배포 될 버전을 적어줌 ex) "release-1.2" 

문제가 있다면 따로 브랜치를 생성하여 해결함

문제가 없다면 main과 develop 브랜치로 merge
```

- Hotfix : 운영 중 버그가 생겼을 때 생성하는 브랜치
```
naming 컨벤션 : hotfix-*

현재 production release에 따라 재배포 될 버전을 적어줌 "hotfix-1.2.1"

문제가 없다면 main과 develop 브랜치로 merge

```
