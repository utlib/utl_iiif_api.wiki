The API all allows to perform requests in the background with a Queuing system. The following settings are used to customise this behaviour. 
```
QUEUE_POST_ENABLED = False # If enabled, all POST requests will be served by a Queueing system with 202 Immediate Response.
QUEUE_PUT_ENABLED = False # If enabled, all PUT requests will be served by a Queueing system with 202 Immediate Response.
QUEUE_DELETE_ENABLED = False # If enabled, all DELETE requests will be served by a Queueing system with 202 Immediate Response.
QUEUE_RUNNER = 'THREAD' # The method for processing background taks in Queue system. Choices are: "PROCESS" or "THREAD" or "CELERY"
BROKER_URL = 'redis://localhost:6379' # Config only if QUEUE_RUNNER is set to "CELERY". RabbitMQ, Redis or any compatible other broker.
```

If queuing is enabled for any method (`POST`, `PUT` or `DELETE`), the client will receive an immediate `202 Request Accepted` response from the API with the following response. 
```json
{
    "status": "http://localhost:8000/queue/5a8da2763b0eb706ca4e100c",
    "message": "Request Accepted"
}
```

While the request is still pending, any `GET` request to the `status` url will result in a `200` response with the partial `Activity` of that request. 
```json
{
    "id": "http://localhost:8000/queue/5a8da3333b0eb706ca4e1028",
    "status": "Pending",
    "activity": {
        "username": "staff",
        "requestPath": "/book1/manifest",
        "requestMethod": "POST",
        "remoteAddress": "127.0.0.1",
        "startTime": "2018-02-21T11:49:55.610000"
    }
}
```

Once the background task is completed, any further `GET` requests to the the `status` url will result in a `200` response that retrieves the `Activity` object of that request.
```json
{
    "id": "http://localhost:8000/activity/5a8da2763b0eb706ca4e100d",
    "username": "staff",
    "requestPath": "/book1/manifest",
    "requestMethod": "POST",
    "remoteAddress": "127.0.0.1",
    "responseCode": 201,
    "startTime": "2018-02-21T11:46:46.175000",
    "endTime": "2018-02-21T11:46:46.900000",
    "queueID": "5a8da2763b0eb706ca4e100c",
    "responseBody": {
        "@id": "http://localhost:8000/book1/manifest",
        "@type": "sc:Manifest"
    },
    "requestBody": { }
}

```
