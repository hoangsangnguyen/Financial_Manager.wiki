# GetStatisticsByMonths
POST : {{domain}}/api/users/:userID/statistics/months
### HEADER : {{token}}
### Body:
```
{
	"from" : "2018-1-1",
	"to" : "2019-1-1"
}
```
### Result:
```
{
    "success": true,
    "message": "Get statistics succeed",
    "results": {
        "incomes": [
            0,
            0,
            0,
            2057058,
            2000,
            0,
            0,
            0,
            0,
            0,
            0,
            0
        ],
        "spendings": [
            0,
            0,
            0,
            762,
            3389,
            0,
            0,
            0,
            0,
            0,
            0,
            0
        ],
        "debts": [
            54,
            0,
            0,
            22348,
            2536,
            0,
            0,
            0,
            0,
            0,
            0,
            0
        ]
    }
}
```