# API Document
## Gitbook
[https://thereweather.gitbook.io/api-docs/](https://thereweather.gitbook.io/api-docs/)

## 회원가입, 로그인, 로그아웃, 탈퇴
### POST /signup
- 회원가입
- Parameters
    - Body
      - id (string)
      - password (string)
      - nickName (string)
      - gender (integer)
      - location (string)
      - user_photo (string)
- Response
  - status: `201`
    ```json
      {
          "id" : "id",
          "user_id" : "user_id",
          "nickName" : "nickName",
          "gender" : "gender",
          "location" : "location",
          "user_photo" : "user_photo"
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
    - Body
      - id (string)
      - userId (string)
      - nickName (string)
      - gender (integer)
      - location (string)
      - user_photo (string)
  - Header
    - Authorization (required) : Access Token
- Response
  - status: `201`
    ```json
    {
      "id" : "pk", 
      "userId" : "userId",
      "nickName" : "nickName",
      "gender" : "gender",
      "location" : "location", 
      "user_photo" : "user_photo",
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
        "로그아웃이 완료되었습니다"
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


### DELETE /remove_user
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
        "nickName" : "nickName",
        "user_photo" : "user_photo",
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


### GET /bookmark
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
        "nickName" : "nickName",
        "user_photo" : "user_photo",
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
        "nickName" : "nickName",
        "user_photo" : "user_photo",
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
        "nickName" : "nickName",
        "user_photo" : "user_photo",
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

### PUT /user_info
- 비밀번호를 제외한 회원 정보 수정
- Parameters
  - Header
    - Authorization (required) : Access Token
  - Body
    - id (string)
    - password (string)
    - nickName (string)
    - gender (integer)
    - location (string)
    - user_photo (string)
- Responses
  - status: `201`
    ```json
    {
        "id" : "id",
        "nickName" : "nickName",
        "gender" : "gender",
        "location" : "location",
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
  - status: `409`
    ```json
    {
    "중복인 정보가 있습니다"
    }
    ```
  - status: `500`
    ```json
    {
        "서버측 에러 입니다"
    }
    ```

### PUT /user_info/password
- 비밀번호 수정
- Parameters
  - Header
    - Authorization (required) : Access Token
  - Body
    - id (string)
    - password (string)
- Responses
    - status: `201`
      ```json
      {
          "id" : "id",
          "user_id" : "user_id"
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
    - status: `500`
      ```json
      {
          "서버측 에러 입니다"
      }
      ```

### PUT /user_info/user_photo
- 프로필 사진 변경
- Parameters
  - Header
    - Authorization (required) : Access Token
  - Body
    - user_photo(string)
- Responses
  - status: `201`
    ```json
    {
        "id" : "id",
        "user_id" : "user_id",
        "user_photo" : "user_photo"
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

## 게시물 작성, 수정, 삭제

### POST /post
- 게시물 작성
- Parameters
  - Header
    - Authorization (required) : Access Token
  - Body
    * post_title (string)
    * weather (string)
    * wind (string)
    * ​temp (string)
    * ​xLocation (string)
    * ​yLocation (string)
    * ​photo (string)
    * post_content (string)
    * top_id (integer)
    * ​bottom_id (integer)
- Responses
  - status: `201`
    ```json
    {
        "id" : "id",
        "userId" : "userId",
        "photo" : "photoImg",
        "post_title" : "post_title",
        "post_content" : "post_content",
        "weather" : "weather",
        "wind" : "wind",
        "temp" : "temp",
        "topId" : "topId",
        "bottomId" : "bottomId",
        "xLocation" : "xLocation",
        "yLocation" : "yLocation",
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

### PUT /edit_post
- 게시물 수정
- Parameters
  - Header
    - Authorization (required) : Access Token
  - Body
    * post_title (string)
    * weather (string)
    * ​wind (string)
    * ​temp (string)
    * ​xLocation (string)
    * ​yLocation (string)
    * ​photo (string)
    * ​post_content
    * ​topId
    * ​bottomId
​- Responses
  - status: `201`
    ```json
    {
        "id" : "id",
        "userId" : "userId",
        "photo" : "photo_img",
        "post_title" : "post_title",
        "post_content" : "post_content",
        "weather" : "weather",
        "wind" : "wind",
        "temp" : "temp",
        "topId" : "topId",
        "bottomId" : "bottomId",
        "xLocation" : "xLocation",
        "yLocation" : "yLocation",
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

### DELETE /delete_post
- 게시물 삭제
- Parameters
  - Header
    - Authorization (required) : Access Token
- Responses
  - status: `200`
    ```json
    {
        "post_id" : "post_id",   
        "post_photo" : "post_photo", 
        "post_content" : "post_content",
        "post_content": "post_content",
        "weather" : "weather",
        "wind" : "wind",
        "temp" : "temp",
        "top_id" : "top_id",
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