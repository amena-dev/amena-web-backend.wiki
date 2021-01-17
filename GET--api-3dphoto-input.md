# `GET` `/api/3dphoto/input`
## Get the 3D photo being processed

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
      "input_id": "string",
      "url": "string(s3 signed URL of input image)",
      "requested_at": int(epoch time)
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
    - Failed: Status `401`

1. Search s3 input bucket by google account id token
    - [Path design for S3 bucket](https://github.com/amena-dev/amena-web-backend/wiki#path-design-for-s3-bucket)

1. Create an s3 signed URL for the target input images
    - [Path design for S3 bucket](https://github.com/amena-dev/amena-web-backend/wiki#path-design-for-s3-bucket)

1. Return the image being processed with the success response.