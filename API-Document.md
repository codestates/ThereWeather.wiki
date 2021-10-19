# API Document
## Gitbook
[https://thereweather.gitbook.io/api-docs/](https://thereweather.gitbook.io/api-docs/)

## 회원가입, 로그인, 로그아웃, 탈퇴
### POST /signup
- 회원가입
- Parameters
    - Body
      - id (required)
      - password (required)
      - nickName (required)
      - gender (required)
      - location (required)
      - userPhoto (required)
- Response
  - status: `201`
    ```json
      {
          "id" : "id",
          "userid" : "userid",
          "nickName" : "nickName",
          "gender" : "gender",
          "location" : "location",
          "userPhoto" : "userPhoto"
      }
    ```
  - status: `400`
    ```json
    {
        "bad request"
    }
    ```

  - status: `409`
    ```json
    {
        "중복된 정보입니다"
    }
    ```

  - status: `500`
    ```json
    {
        "서버측 에러 입니다"
    }
    ```


### POST /login
- 로그인
- Parameters
  - Header
    - Authorization (required) : Access Token
- Response
  - status: `201`
    ```json
    {
      "id" : "pk", 
      "userId" : "userId",
      "nickname" : "nickname",
      "gender" : "gender",
      "location" : "location", 
      "userphoto" : "userphoto",
      "createdAt" : "createdAt", 
      "updatedAt" : "updatedAt"
    }
    ```
  - status: `400`
    ```json
    {
        "bad request"
    }
    ```
  - status: `401`
    ```json
    {
        "로그인 상태가(토큰)이 유효하지 않습니다"
    }
    ```
  - status: `500`
    ```json
    {
        "서버측 에러 입니다"
    }
    ```

### POST /signout
- 로그아웃
- Parameters
  - Header
    - Authorization(required) : Access Token
- Response
  - status: `200`
    ```json
    {
        "success logout"
    }
    ```

  - status: `400`
    ```json
    {
        "bad request"
    }
    ```

  - status: `401`
    ```json
    {
        "로그인 상태가(토큰)이 유효하지 않습니다"
    }
    ```

  - status: `500`
    ```json
    {
        "서버측 에러 입니다"
    }
    ```


### DELETE /removeUser
- 탈퇴
- Parameters
  - Header
    - Authorization(required) : Access Token
- Response
  - status: `200`
    ```json
    {
        "회원정보가 삭제되었습니다"
    }
    ```
  - status: `400`
    ```json
    {
        "bad request"
    }
    ```

  - status: `401`
    ```json
    {
        "로그인 상태가(토큰)이 유효하지 않습니다"
    }
    ```

  - status: `500`
    ```json
    {
        "서버측 에러 입니다"
    }
    ```

## 회원 정보 조회
### GET /mypage
- 마이페이지
- Parameters
  - Header
    - Authorization (required) : Access Token
- Response
  - status: `200`
    ```json
    {
        "id" : "id",
        "userId" : "userId",
        "nickname" : "nickname",
        "userPhoto" : "userPhoto",
        "gender" : "gender",
        "location" : "location",
        "postphoto" : "postphoto"
    }
    ```
  - status: `401`
    ```json
    {
        "로그인 상태가(토큰)이 유효하지 않습니다"
    }
    ```
  - status: `500`
    ```json
    {
        "서버측 에러 입니다"
    }
    ```


### GET /home
- 메인페이지
- Parameters
  - Header
    - Authorization (required) : Access Token
- Response
  - status: `200`
    ```json
    { 
        "id" : "id",
        "userId" : "userId"
    }
    ```
  - status: `400`
    ```json
    {
        "bad request"
    }
    ```
  - status: `401`
    ```json
    {
        "로그인 상태가(토큰)이 유효하지 않습니다"
    }
    ```
  - status: `500`
    ```json
    {
        "서버측 에러 입니다"
    }
    ```


### GET /like
- 즐겨찾기 누른 게시물
- Parameters
  - Header
    - Authorization (required) : Access Token
- Response
  - status: `200`
    ```json
    {
        "id" : "id",
        "userId" : "userId",
        "location" : "location",
        "postphoto" : "postphoto",
        "weather" : "weather",
        "wind" : "wind",
        "temp" : "temp",
        "xLocation" : "xLocation",
        "yLocation" : "yLocation"
    }
    ```
  - status: `400`
    ```json
    {
        "bad request"
    }
    ```
  - status: `401`
    ```json
    {
        "로그인 상태가(토큰)이 유효하지 않습니다"
    }
    ```
  - status: `500`
    ```json
    {
        "서버측 에러 입니다"
    }
    ```

### GET /map
- 지도
- Parameters
  - Header
    - Authorization (required) : Access Token
- Response
  - status: `200`
    ```json
    {
        "id" : "id",
        "userId" : "userId",
        "nickname" : "nickname",
        "userPhoto" : "userPhoto",
        "gender" : "gender",
        "location" : "location",
        "postphoto" : "postphoto"
    }
    ```
  - status: `400`
    ```json
    {
        "bad request"
    }
    ```
  - status: `401`
    ```json
    {
        "로그인 상태가(토큰)이 유효하지 않습니다"
    }
    ```
  - status: `500`
    ```json
    {
        "서버측 에러 입니다"
    }
    ```


### GET /codi
- 옷차림
- Parameters
  - Header
    - Authorization (required) : Access Token
- Response
  - status: `200`
    ```json
    {
        "id" : "id",
        "userId" : "userId",
        "nickname" : "nickname",
        "userPhoto" : "userPhoto",
        "gender" : "gender",
        "location" : "location",
        "postphoto" : "postphoto"
    }
    ```
  - status: `400`
    ```json
    {
        "bad request"
    }
    ```
  - status: `401`
    ```json
    {
        "로그인 상태가(토큰)이 유효하지 않습니다"
    }
    ```
  - status: `500`
    ```json
    {
        "서버측 에러 입니다"
    }
    ```


### GET /auth
- 인증
- Parameters
  - Header
    - Authorization (required) : Access Token
- Response
  - status: `200`
    ```json
    {
        "id" : "id",
        "userId" : "userId",
        "nickname" : "nickname",
        "userPhoto" : "userPhoto",
        "gender" : "gender",
        "location" : "location",
        "postphoto" : "postphoto"
    }
    ```
  - status: `400`
    ```json
    {
        "bad request"
    }
    ```
  - status: `401`
    ```json
    {
        "로그인 상태가(토큰)이 유효하지 않습니다"
    }
    ```
  - status: `500`
    ```json
    {
        "서버측 에러 입니다"
    }
    ```

## 회원 정보 수정


## 게시물 작성, 수정, 삭제





