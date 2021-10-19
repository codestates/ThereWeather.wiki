# Worklog

<details>
<summary>박경훈</summary>
<div markdown="1">       

* position:
* github ID: kingshuny 
* stack:
* Contributions

</div>
</details>


<details>
<summary>이상아</summary>
<div markdown="1">       

* position:
* github ID: oldiepuppie
* stack:
* Contributions


</div>
</details>


<details>
<summary>홍현정</summary>
<div markdown="1">       

* position:
* github ID: emily-hong
* stack:
* Contributions

</div>
</details>


<details>
<summary>오선화</summary>
<div markdown="1">       

* position:
* github ID: xuanhee16
* stack:
* Contributions

</div>
</details>

# Team Rule
## 커밋 메시지 규칙
- 커밋메시지는 헤더만 작성.
- 커밋메시지 작성시 아래 첨부한 type을 헤더앞부분에 작성한다.
- type작성 후 ":"을 타이핑하고, 필요한설명을 부연설명하여 헤더를 마무리한다.
예시 
```jsx 
fix: 업로드 기능 버그 수정완료
```
### type종류
- Feat 새로운 기능을 추가할 경우
- Fix 버그를 고친 경우 
- Design CSS 등 사용자 UI 디자인 변경
- !BREAKING CHANGE 커다란 API 변경의 경우 
- !HOTFIX 급하게 치명적인 버그를 고쳐야하는 경우 
- Style 코드 포맷 변경, 세미 콜론 누락, 코드 수정이 없는 경우 
- Refactor 프로덕션 코드 리팩토링 
- Comment 필요한 주석 추가 및 변경 
- Docs 문서를 수정한 경우 
- Test 테스트 추가, 테스트 리팩토링(프로덕션 코드 변경 X) 
- Chore 빌드 태스트 업데이트, 패키지 매니저를 설정하는 경우(프로덕션 코드 변경 X) 
- Rename 파일 혹은 폴더명을 수정하거나 옮기는 작업만인 경우 
- Remove 파일을 삭제하는 작업만 수행한 경우

## 의사소통
- 기본적인 소통은 게더서버와 디스코드서버를 통해 한다.

## Lint 규칙
semistandard 를 따릅니다.

주요 규칙
- space는 두 칸, 탭 사용 x
- 오직 single quote만 사용, 템플릿 리터럴은 표현식 사용할때만 사용하세요.
- var 는 사용하지 않습니다.
- 키워드 다음엔 스페이스 하나를 띄워주세요.
- 더 많은 정보는 https://standardjs.com/rules.html 를 참고하세요.
- 위 링크의 룰에서 오직 한 가지만 예외입니다. 세미 콜론 사용을 허용합니다.


## 브랜치 이름 형식
|종류|사용패턴|특징|
|:---:|:---:|:---:|
|master|master|가장 최신의 배포된 버전|
|Dev|Dev|릴리즈 계획에 따라 github에서 기본 브랜치로 지정|
|feature|feature/이슈번호-이름|Dev에 병합|


## PR 형식
- 불필요한 코멘트는 시간 낭비이므로 지양.

- 앞부분에는 client코드 수정인지, server코드 수정인지 표기

- 두번째에는 코멘트 작성

- 단순 줄바꿈 코드수정인경우 “Just line change” 코멘트 작성 

- 작업중인 코드인경우 "Work in Progress" 코멘트 작성

- 작업완료된 코드인 경우 "review-needed"코멘트 작성

- 끝부분에는 무엇을 수정하였는지 작성합니다.


- PR 제목
```jsx 
[Client] Just line change / edit: readme
```
- PR 본문
```jsx 
### PR 타입
-[] 기능 추가
-[] 기능 삭제
-[] 버그 수정
-[] 배포관련 코드 업데이트

### 반영 브랜치
ex) Feature/login -> dev

### 변경 사항
ex) 소셜 로그인 기능 추가.
```

## 변수 이름 - Camel-case
- 예시 clientLogin

## 파일 & 생성자 이름 - Pascal-case
- 예시 ClientSide

## node & npm 버전 통일
- node v16.11.0
- npm v8.0.0