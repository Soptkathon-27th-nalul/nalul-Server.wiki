## 사진 리스트 요청
METHOD | PATH | EXPLANATION
---- | ---- | ---- 
GET | /lists/:classId | 사진 리스트 요청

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
```
NONE
```
**사진 리스트 가져오기 성공**
```
{
    "status": 200,
    "success": true,
    "message": "게시글에 대한 질문 가져오기 성공",
    "data": [
        {
            "questionText": "냄새를 못 맡는다면 어떨 것 같나요? ",
            "imgUrl": "/parhhhhhh",
            "contents": "슬퍼요ㅠ_ㅠ"
        },
        {
            "questionText": "다른 사람들이 말하는 나만의 냄새가 있나요? ",
            "imgUrl": "/parhhsdfsdfshhhh",
            "contents": "꽃내"
        }
    ]
}
```
**사진 리스트 가져오기 실패**
```
{
    "status": 400,
    "success": false,
    "message": "사진 리스트 없습니다."
}
```
**INTERNAL SERVER ERROR**
```
{
    "status": 500,
    "message": "서버 내부 에러"
}
```