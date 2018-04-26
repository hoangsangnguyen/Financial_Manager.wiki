# Create Income General
Post: {{domain}}/api/users/:userID/incomes
### Header : {{token}}
### Body:
```
{
	"date" : "2018-4-4",
	"detail" : "From brother",
	"amount" : 1000000
}
```
### Result
```
{
    "success": true,
    "message": "Create inCome succeed.",
    "results": null
}
```

# Create Income for jar
Post: {{domain}}/api/users/:userID/jars/:jarID/incomes
### Header : {{token}}
### Body
```
{
	"date" : "2018-4-4",
	"detail" : "From parent",
	"amount" : 1000000
}
```
### Result
```
{
    "success": true,
    "message": "Create income succeed",
    "results": {
        "_id": "2ca0e8a7-fdcb-4b8c-91ef-c065ee12d684",
        "date": "2018-04-04T00:00:00",
        "detail": "From parent",
        "amount": 1000000
    }
}
```

# Get incomes for jar
GET: {{domain}}/api/users/:userID/jars/:jarID/incomes
### Header : {{token}}
### Results
```
{
    "success": true,
    "message": "Get incomes succeed",
    "results": [
        {
            "_id": "5eb1b93d-9627-4566-a652-45b5ec429ed1",
            "date": "2000-01-02T00:00:00",
            "detail": "mua đồ",
            "amount": 100
        },
        {
            "_id": "2ca0e8a7-fdcb-4b8c-91ef-c065ee12d684",
            "date": "2018-04-04T00:00:00",
            "detail": "From parent",
            "amount": 1000000
        },
        {
            "_id": "5d1fc680-553a-40e1-a0da-f97851794eb2",
            "date": "2018-04-04T00:00:00",
            "detail": "From brother",
            "amount": 100000
        }
    ]
}
```

# Get income by ID
GET: {{domain}}/api/users/:userID/jars/:jarID/incomes/:incomeID
### Header : {{token}}
### Result
```
{
    "success": true,
    "message": "Get income succeed",
    "results": {
        "_id": "5eb1b93d-9627-4566-a652-45b5ec429ed1",
        "date": "2000-01-02T00:00:00",
        "detail": "mua đồ",
        "amount": 100
    }
}
```

# Filter income by period time
GET: {{domain}}/api/users/:userID/jars/:jarID/incomes?from=yyyy-mm-dd&to=yyyy-mm-dd
### HEADER : {{token}}
### Result
```
{
    "success": true,
    "message": "Get incomes succeed",
    "results": [
        {
            "_id": "5eb1b93d-9627-4566-a652-45b5ec429ed1",
            "date": "2000-01-02T00:00:00",
            "detail": "mua đồ",
            "amount": 100
        },
        {
            "_id": "2ca0e8a7-fdcb-4b8c-91ef-c065ee12d684",
            "date": "2018-04-04T00:00:00",
            "detail": "From parent",
            "amount": 1000000
        },
        {
            "_id": "5d1fc680-553a-40e1-a0da-f97851794eb2",
            "date": "2018-04-04T00:00:00",
            "detail": "From brother",
            "amount": 100000
        }
    ]
}
```