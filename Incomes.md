# Create Income General
Post: {{domain}}/api/users/:userID/jars/incomes
### Header : {{token}}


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
