cloud duster api 문서입니다. 

# 추억 저장하기
## Syntax
```
POST /memory
-d {
   'nickname': 'nickname',
   'image': 'image url',
   'text': '작별인사', 
   'location': 'string',
   'size': '보낼 사진의 용량'
}
```
**location 값**
- `MOUNTAIN`: 산
- `SEA`: 바다
- `SKY`: 하늘

## Response
**업로드 성공**
```
status code: 201
{
    "Memory added"
}
```

**업로드 실패**
```
status code: 500
{
   'Database error'
}
```