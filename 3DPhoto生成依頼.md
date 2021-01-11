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
Status: `200`
```
{
  "status": "string:success"
  "id": "string"
}
```

#### Failed
```
{
  "status": "string:failed"
  "message": "string"
}
```

### Process Flow
```