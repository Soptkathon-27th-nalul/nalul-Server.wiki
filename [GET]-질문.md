## 현재 들리는 소리 정보 요청
METHOD | PATH | EXPLANATION
---- | ---- | ---- 
GET | /sound | 현재 들리는 소리 정보 요청

### req Header
```
accessToken : "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJpZHgiOjgsIm5hbWUiOiLsp4DtmJwiLCJpYXQiOjE1OTcxMTEzNDMsImV4cCI6MTU5NzExNDk0MywiaXNzIjoiZHVrc3VuZyJ9.VE1M6XqCZyrXZry9GWrvmuiMHfSK6BM9iizEkJ3nzoc"
```
### req Body
```
NONE
```

- - - 
### res Body
**현재 들리는 소리 정보 가져오기 성공**
```
{
    "status": 200,
    "success": true,
    "message": "현재 소리 정보 가져오기 성공",
    "data": [
        {
            "soundIdx": 88,
            "class": "motor",
            "eventdate": "2020-08-17T02:10:35.000Z",
            "sound_userIdx": 1
        }
    ]
}
```
**현재 들리는 소리 정보 가져오기 실패**
* 컴퓨터에서 소리를 안듣고 있다면 = 5초 안에 저장된 소리가 없음
```
{
    "status": 400,
    "success": false,
    "message": "현재 소리 정보가 없습니다."
}
```
**INTERNAL SERVER ERROR**
```
{
    "status": 500,
    "message": "서버 내부 에러"
}
```