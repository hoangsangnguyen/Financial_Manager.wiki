#Get Jars List for User
Get : {{domain}}/api/users/:userID/jars
### Header : {{token}}
### Result
```
{
    "success": true,
    "message": "Get jars succeed",
    "results": [
        {
            "_id": "85154976-47e8-4f92-a529-13a028efff4f",
            "type": "Tiết kiệm dài hạn",
            "incomes": 0,
            "posDebts": 0,
            "negWaittingDebts": 0,
            "negReadyDebts": 0,
            "negDoneDebts": 0,
            "spendings": 0,
            "avaiableAmount": 0
        },
        {
            "_id": "5f964c24-cccc-4405-8bdc-1db2c869ea89",
            "type": "Thụ hưởng",
            "incomes": 0,
            "posDebts": 0,
            "negWaittingDebts": 0,
            "negReadyDebts": 0,
            "negDoneDebts": 0,
            "spendings": 0,
            "avaiableAmount": 0
        },
        {
            "_id": "638e81c9-6808-4394-a98f-90483b93e4d7",
            "type": "Giáo dục",
            "incomes": 0,
            "posDebts": 0,
            "negWaittingDebts": 0,
            "negReadyDebts": 0,
            "negDoneDebts": 0,
            "spendings": 0,
            "avaiableAmount": 0
        },
        {
            "_id": "c7b54323-484d-438c-b0bb-9219f4422f1c",
            "type": "Nhu cầu thiết yếu",
            "incomes": 0,
            "posDebts": 0,
            "negWaittingDebts": 0,
            "negReadyDebts": 0,
            "negDoneDebts": 0,
            "spendings": 0,
            "avaiableAmount": 0
        },
        {
            "_id": "53464822-cf09-4924-9311-b5a310eb71e9",
            "type": "Cho đi",
            "incomes": 0,
            "posDebts": 0,
            "negWaittingDebts": 0,
            "negReadyDebts": 0,
            "negDoneDebts": 0,
            "spendings": 0,
            "avaiableAmount": 0
        },
        {
            "_id": "ad3f5091-c68b-44e0-83c8-c8694a6bf3f1",
            "type": "Tự do tài chính",
            "incomes": 0,
            "posDebts": 0,
            "negWaittingDebts": 0,
            "negReadyDebts": 0,
            "negDoneDebts": 0,
            "spendings": 0,
            "avaiableAmount": 0
        }
    ]
}
```

# Get Jar By Id
Get : {{domain}}/api/users/:userID/jars/:jarID
### Header : {{token}}
### Result
```
{
    "success": true,
    "message": "Get jar succeed",
    "results": {
        "_id": "85154976-47e8-4f92-a529-13a028efff4f",
        "type": "Tiết kiệm dài hạn",
        "incomes": 0,
        "posDebts": 0,
        "negWaittingDebts": 0,
        "negReadyDebts": 0,
        "negDoneDebts": 0,
        "spendings": 0,
        "avaiableAmount": 0
    }
}
```
