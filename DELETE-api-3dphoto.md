# `GET` `/api/3dphoto`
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
    - Failed: Status 401

1. Search processing_image table by google account id token
    - [[DB Design]]

1. Create an s3 signed URL for the target input images
    - Path: Bucket://{{google-account-id}}/{{processing_image table id}}/input.jpg
    - [[Path design for S3 bucket]]

1. Return the image being processed with the success response.