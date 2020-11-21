## 회원가입
METHOD | PATH | EXPLANATION
---- | ---- | ---- 
POST | /users | uuid 발송 및 토큰, 최근사진 9장 수신

### req Header
```
NONE
```
### req Body
```
{
    "uuid": "dkfdlafkjdglahk",
}
```

- - - 
### res Body
**User 테이블에 uuid가 존재하지 않을 때**
```
{
    "status": 200,
    "success": true,
    "message": "성공",
    "data": 
        {
            "accessToken": "lasdkgjalk",
            "recent9Pictures": [
                   "0",
                   "0",
                   "0",
                   "0",
                   "0",
                   "0",
                   "0",
                   "0",
                   "0"]
        }
}
```
**User 테이블에 uuid가 존재하지 않을 때**
```
{
    "status": 201,
    "success": true,
    "message": "성공",
    "data": 
        {
            "accessToken": "lasdkgdfjkshdkjfshdkjfbsdkjnbsdkgbnjslkgmlksgnksdnlksgalk",
            "recent9Pictures": [
            "url",
            "url",
            "0",
            "url",
            "url",
            "url",
            "0",
            "url",
            "url"]
        }
}
```
**INTERNAL SERVER ERROR**
```
{
    "status": 500,
    "message": "서버 내부 에러"
}
```