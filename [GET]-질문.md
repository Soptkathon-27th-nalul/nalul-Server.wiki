## 게시글에 대한 질문 요청
METHOD | PATH | EXPLANATION
---- | ---- | ---- 
GET | /posts/:classId| 게시글에 대한 질문 요청

### req Header
```
accessToken : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjgsIm5hbWUiOiLsp4DtmJwiLCJpYXQiOjE1OTcxMTEzNDMsImV4cCI6MTU5NzExNDk0MywiaXNzIjoiZHVrc3VuZyJ9.VE1M6XqCZyrXZry9GWrvmuiMHfSK6BM9iizEkJ3nzoc"
```
### req Query
KEY | EXPLANATION | TYPE | 
---- | ---- | ---- 
classId | 얼굴 부위의 고유 번호 | INTEGER

- - - 
### res Body
**게시글에 대한 질문 가져오기 성공**
* questionId를 가지고 있다가 [POST] /posts 요청시 함께 보내야 함.
```
{
    "status": 200,
    "success": true,
    "message": "게시글에 대한 질문 가져오기 성공",
    "data": [
        {
            "questionId": 10,
            "questionText": "냄새를 못 맡는다면 어떨 것 같나요? "
        }
    ]
}
```
**게시글에 대한 질문 가져오기 실패**
```
{
    "status": 400,
    "success": false,
    "message": "게시글에 대한 질문이 없습니다."
}
```
**INTERNAL SERVER ERROR**
```
{
    "status": 500,
    "message": "서버 내부 에러"
}
```