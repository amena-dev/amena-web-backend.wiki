# `DELETE` `/api/3dphoto/input`
## Cancel 3D photo generation request

### Request

#### Header
```
Authorization: Bearer $GOOGLE_ACCOUNT_ID_TOKEN
```

#### Body
```
{
  "input_id": "string"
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

1. Delete the target image from the input image bucket in S3.
    - [Path design for S3 bucket](https://github.com/amena-dev/amena-web-backend/wiki#path-design-for-s3-bucket)
    - If not found, continue

1. Delete the target queue from the SQS.
    - If not found, continue

1. Return a success response.