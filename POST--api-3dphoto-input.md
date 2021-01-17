# `POST` `/api/3dphoto/input`
## Request to generate a 3D photo

### Request

#### Header
```
Authorization: Bearer $GOOGLE_ACCOUNT_ID_TOKEN
```

#### Body
```
{
  "base64": "string (Base64 image)"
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
1. Verification of $GOOGLE_ACCOUNT_ID_TOKEN.
    - Failed: Status `401`

1. Verify that the number of requests for the account in question does not exceed the limit by referring to the s3 input bucket.
    - Failed: Status `429`

1. Verify the number of analyses in progress for the entire system.
    - Failed: Status `429`

1. Verify the image data format.
    - Failed: Status `400`

1. Add processing request to MQ.
    - [MQ Design](https://github.com/amena-dev/amena-web-backend/wiki#message-design-of-mq)

1. Save the image to the input image bucket in S3.
    - [Path design for S3 bucket](https://github.com/amena-dev/amena-web-backend/wiki#path-design-for-s3-bucket)

1. Return a success response.j