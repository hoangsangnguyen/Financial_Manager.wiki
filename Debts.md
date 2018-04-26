# Create Debt
POST : {{domain}}/api/users/:userID/jars/:jarID/debts
### Header : {{token}}
### Body
```
{
  "date" : "2018-04-13",
  "detail" : "Muon Ao Son",
  "amount" : 12,
  "origin" : "friend",
  "state" : "Ready",
  "isPositive" : false
}
```
### Result
```
{
    "success": true,
    "message": "Create debt succeed",
    "results": {
        "_id": "afd0326d-137f-46f1-bab2-5336e7945de0",
        "date": "2018-04-13T00:00:00",
        "detail": "Muon Ao Son",
        "amount": 12,
        "origin": "friend",
        "state": "Ready",
        "isPositive": false
    }
}
```

# Get debts for jar
GET : {{domain}}/api/users/:userID/jars/:jarID/debts
### Header : {{token}}
### Result
```
{
    "success": true,
    "message": "Get debts succeed",
    "results": [
        {
            "_id": "afd0326d-137f-46f1-bab2-5336e7945de0",
            "date": "2018-04-13T00:00:00",
            "detail": "Muon Ao Son",
            "amount": 12,
            "origin": "friend",
            "state": "Ready",
            "isPositive": false
        }
    ]
}
```
# Get debt by ID
GET : {{domain}}/api/users/:userID/jars/:jarID/debts/debtID
### HEADER : {{token}}
### Result
```
    "success": true,
    "message": "Get debt succeed",
    "results": {
        "_id": "afd0326d-137f-46f1-bab2-5336e7945de0",
        "date": "2018-04-13T00:00:00",
        "detail": "Muon Ao Son",
        "amount": 12,
        "origin": "friend",
        "state": "Ready",
        "isPositive": false
    }
}
```

# Delete Debt
DELETE : {{domain}}/api/users/:userID/jars/:jarID/debts/debtID
### Header : {{token}}
### Result 
```
{
    "success": true,
    "message": "Delete debt succeed",
    "results": null
}
```
# UPDATE Debt
PUT : {{domain}}/api/users/:userID/jars/:jarID/debts/debtID
### HEADER : {{token}}
### Body
```
{
            "date": "2018-04-05T00:00:00",
            "detail": "Muon mua ao",
            "amount": 55,
            "origin": "friends",
            "state": "ready",
            "isPositive": false
}
```
### Result
```
{
    "success": true,
    "message": "Update debt succeed",
    "results": {
        "_id": "fe83a329-909f-494d-b8ec-6f0a9b317d02",
        "date": "2018-04-05T00:00:00",
        "detail": "Muon mua ao",
        "amount": 55,
        "origin": "friends",
        "state": "Ready",
        "isPositive": false
    }
}
```

# GET Debts for jar with filter
GET : {{domain}}/api/users/:userID/jars/:jarID/debts?isPositive=false
### HEADER : {{token}}
### Result
```
{
    "success": true,
    "message": "Get debts succeed",
    "results": [
        {
            "_id": "fe83a329-909f-494d-b8ec-6f0a9b317d02",
            "date": "2018-04-05T00:00:00",
            "detail": "Muon mua ao",
            "amount": 55,
            "origin": "friends",
            "state": "Ready",
            "isPositive": false
        }
    ]
}
```