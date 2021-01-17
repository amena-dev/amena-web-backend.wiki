Welcome to the amena-web-backend wiki!

# API Reference
|Method:Path|Details|
|---|---|
|POST /api/version|Get the web backend version.|
|[[POST /api/3dphoto/input]]|Request to generate a 3D photo.|
|[[GET /api/3dphoto/input]]|Get the 3D photo being processed.|
|[[DELETE /api/3dphoto/input]]|Cancel 3D photo generation request.| 
|[[GET /api/3dphoto/output]]|Get the 3D photo result.|

# Path design for S3 bucket
|Bucket|Path|Description|
|---|---|---|
|amena-input-bucket|/{account_id}/{input_id}/input.jpg|Image waiting to be processed.|
|amena-output-bucket|/{account_id}/{input_id}/output.jpg|Processed image.|

※ input-id: id of SQS's queue.

# Message design of MQ
```
{
  "account_id": "string"
  "type": "string(ex. 3dphoto)"
}
```