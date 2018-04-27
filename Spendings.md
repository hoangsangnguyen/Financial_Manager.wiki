# Create Spending
POST : {{domain}}/api/users/:userID/jars/:jarID/spendings
### HEADER : {{token}}
### Body
```
{
	"date" : "2018-4-10",
	"detail" : "an hang2",
	"amount" : 110
	
}
```
### Result
```
{
    "success": true,
    "message": "Create spending succeed",
    "results": {
        "_id": "47a6c198-cf1e-4de3-bad0-32d9c56818e0",
        "date": "2018-04-10T00:00:00",
        "detail": "an hang2",
        "amount": 110
    }
}
```

# Get spending for jar
GET : {{domain}}/api/users/:userID/jars/:jarID/spendings
### HEADER : {{token}}
### Result
```
{
    "success": true,
    "message": "Get spendings for jar succeed",
    "results": [
        {
            "_id": "47a6c198-cf1e-4de3-bad0-32d9c56818e0",
            "date": "2018-04-10T00:00:00",
            "detail": "an hang2",
            "amount": 110
        }
    ]
}
```
# Get Spending by ID
GET : {{domain}}/api/users/:userID/jars/:jarID/spendings/:spendingID
### HEADER : {{token}}
### Result
```
{
    "success": true,
    "message": "Get Spending succeed",
    "results": {
        "_id": "47a6c198-cf1e-4de3-bad0-32d9c56818e0",
        "date": "2018-04-10T00:00:00",
        "detail": "an hang2",
        "amount": 110
    }
}
```
# Filter spending by period
GET : {{domain}}/api/users/:userID/jars/:jarID/spendings?from=yyyy-mm-dd&to=yyyy-mm-dd
### Header : {{token}}
### Result
```
{
    "success": true,
    "message": "Get spendings for jar succeed",
    "results": [
        {
            "_id": "e8fd2cd7-0066-4dc8-a2ac-df84f5b1afcc",
            "date": "2018-04-10T00:00:00",
            "detail": "an hang3",
            "amount": 110
        }
    ]
}
```


