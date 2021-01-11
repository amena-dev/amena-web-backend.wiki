# `GET` `/api/3dphoto/result`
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
1. Verification of $GOOGLE_ACCOUNT_ID_TOKEN
    - Failed: Status 401

1. Create an s3 signed URL for the target output images
    - Path: Bucket://{{google-account-id}}/*/output.jpg
    - [[Path design for S3 bucket]]

1. Return the output images with the success response.