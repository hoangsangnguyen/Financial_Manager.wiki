# Get all notifications for user
GET : {{domain}}/api/users/:userID/notifications/all
### HEADER: {{token}}
### Result:
```
{
    "success": true,
    "message": "Get all notifications for user succeed",
    "results": [
        {
            "_id": "a045fabd-c48c-4234-a8f5-e462025a2154",
            "name": "mua nha",
            "date": "2000-01-02T00:00:00",
            "userID": "b9b9592d-c92e-45a6-aa72-f1ddb39f19b4"
        },
        {
            "_id": "02c31448-d3ab-40ca-9b47-73f6ac1bce6a",
            "name": "dat 1 trieu do",
            "date": "2020-01-02T00:00:00",
            "userID": "b9b9592d-c92e-45a6-aa72-f1ddb39f19b4"
        }
    ]
}
```

# Get next notifications for user
GET: {{domain}}/api/users/:userID/notifications/next
### HEADER: {{token}}
### Result:
```
{
    "success": true,
    "message": "Get next notifications for user succeed",
    "results": [
        {
            "_id": "02c31448-d3ab-40ca-9b47-73f6ac1bce6a",
            "name": "dat 1 trieu do",
            "date": "2020-01-02T00:00:00",
            "userID": "b9b9592d-c92e-45a6-aa72-f1ddb39f19b4"
        }
    ]
}
```

# Get notification By Id
GET : {{domain}}/api/users/:userID/Notifications/:notificationID
### HEADER: {{token}}
### Result:
```
{
    "success": true,
    "message": "Get notification succeed",
    "results": {
        "_id": "02c31448-d3ab-40ca-9b47-73f6ac1bce6a",
        "name": "dat 1 trieu do",
        "date": "2020-01-02T00:00:00",
        "userID": "b9b9592d-c92e-45a6-aa72-f1ddb39f19b4"
    }
}
```

# Create Notification
POST: {{domain}}/api/users/:userID/notifications
### HEADER: {{token}}
### BODY : 
```
{
	"name" : "dat 1 trieu do",
	"date" : "2020-1-2"
}
```
### Result:
```
{
    "success": true,
    "message": "Create notification succeed",
    "results": {
        "_id": "02c31448-d3ab-40ca-9b47-73f6ac1bce6a",
        "name": "dat 1 trieu do",
        "date": "2020-01-02T00:00:00",
        "userID": "b9b9592d-c92e-45a6-aa72-f1ddb39f19b4"
    }
}
```

# Update Notification
PUT : {{domain}}/api/users/:userID/Notifications/:notificationID
### HEADER: {{token}}
### BODY : 
```
{

	"name" : "Dat 5 trieu do",
	"date" : "2020-1-2"
}
```
### Result
```
{
    "success": true,
    "message": "Update notification succeed",
    "results": {
        "_id": "02c31448-d3ab-40ca-9b47-73f6ac1bce6a",
        "name": "Dat 5 trieu do",
        "date": "2020-01-02T00:00:00",
        "userID": "b9b9592d-c92e-45a6-aa72-f1ddb39f19b4"
    }
}
```

# Delete Notification
DELETE : {{domain}}/api/users/:userID/Notifications/:notificationID
### HEADER: {{token}}
### Result
```
{
    "success": true,
    "message": "Delete notification 02c31448-d3ab-40ca-9b47-73f6ac1bce6a succeed",
    "results": null
}
```