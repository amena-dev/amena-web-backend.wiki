# `POST` `api/3dphoto`

### Request

#### Header
```
Authorization: Bearer $GOOGLE_ACCOUNT_ID_TOKEN
```

#### Body
```
{
  "image-base64": "string (Base64 image)"
}
```

### Response
#### Success
Status: `204`

#### Failed
```
{
  "message": "string"
}
```

### Processing Flow
1. $GOOGLE_ACCOUNT_ID_TOKENの検証
    - Failed: Status `401`
1. processing_image tableを参照し当該アカウントの依頼数が制限を超えていないか検証
    - Failed: Status `429`
1. 画像データ形式の検証
    - Failed: Status `400`
1. processing_image tableへ新規レコードをinsert
    - [[DB設計]]
1. S3のinput image bucketへ画像を保存
    - Path: Bucket://{{google-account-id}}/{{processing_image table id}}/input.jpg
1. 正常系レスポンスを返す