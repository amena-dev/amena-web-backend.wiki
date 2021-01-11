# `DELETE` `/api/3dphoto`
## Cancel 3D photo generation request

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
1. Verification of $GOOGLE_ACCOUNT_ID_TOKEN
    - Failed: Status 401

1. Delete the target image from the input image bucket in S3
    - Path: Bucket://{{google-account-id}}/{{processing_image table id}}/input.jpg
    - [Path design for S3 bucket](https://github.com/amena-dev/amena-web-backend/wiki#path-design-for-s3-bucket)
    - If not found, continue

1. Return a success response