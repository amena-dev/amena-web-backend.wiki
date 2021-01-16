# `GET` `/api/3dphoto/output`
## Get the 3D photo result

### Request

#### Header
```
Authorization: Bearer $GOOGLE_ACCOUNT_ID_TOKEN
```

### Response
#### Success
Status: `200`  
Body:
```
{
  "results": [
    {
      "id": int
      "url": "string(s3 signed URL of output image)"
      "expired_at": int(epoch time)
    },
    ...
  ]
}
```

#### Failed
```
{
  "message": "string"
}
```

### Processing Flow
1. Verification of $GOOGLE_ACCOUNT_ID_TOKEN.
    - Failed: Status `401`

1. Create an s3 signed URL for the target output images.
    - [Path design for S3 bucket](https://github.com/amena-dev/amena-web-backend/wiki#path-design-for-s3-bucket)

1. Return the output images with the success response.