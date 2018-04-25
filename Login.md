# Create User
Post :  {{domain}}/api/users
```
{
	"firstName" : "Nguyen",
	"lastName" : "Sang5",
	"email" : "sang2@example.com",
	"phone" : "0123456789",
	"username" : "sangnguyen5",
	"password" : "123"
}
```

Results :
```
{
    "success": true,
    "message": "Create user succeed",
    "results": {
        "_id": "85569501-c297-4132-964b-38aae3bfd90c",
        "firstName": "Nguyen",
        "lastName": "Sang5",
        "email": "sang2@example.com",
        "phone": "0123456789",
        "userName": "sangnguyen5",
        "password": "123",
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1bmlxdWVfbmFtZSI6InNhbmduZ3V5ZW41IiwibmJmIjoxNTI0MDIxODI1LCJleHAiOjE1MjQ2MjY2MjUsImlhdCI6MTUyNDAyMTgyNSwiaXNzIjoiaHR0cDovL2xvY2FsaG9zdDo1MDE5MSIsImF1ZCI6Imh0dHA6Ly9sb2NhbGhvc3Q6NTAxOTEifQ.jbGLHkmLntfgd3KJ95Uj-MWf_-X3KWAlgn4_DKUuoQg"
    }
}
```

# Get User By Id
Get : {{domain}}/api/users/:userID
Header: {{token}}
=> Result
```
{
    "success": true,
    "message": "Get user succeed",
    "results": {
        "_id": "519046ca-7ec4-4664-9bec-af50d825075a",
        "firstName": "sang",
        "lastName": "nguyen",
        "email": "sang@example.com",
        "phone": "0123456",
        "userName": "sang",
        "password": "123",
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1bmlxdWVfbmFtZSI6InNhbmciLCJuYmYiOjE1MjM4NDM2NzAsImV4cCI6MTUyNDQ0ODQ3MCwiaWF0IjoxNTIzODQzNjcwLCJpc3MiOiJodHRwOi8vbG9jYWxob3N0OjUwMTkxIiwiYXVkIjoiaHR0cDovL2xvY2FsaG9zdDo1MDE5MSJ9.E844zf9PJU6uxp27FXV5CNhQqxabLsu6TNUekrCE2BE"
    }
}
```

# Login
Post : {{domain}}/api/users/login
\n Body
```
{
  "userName" : "sang",
  "password" : "123"
}
```
=> Result
```
{
    "success": true,
    "message": "Login succeed",
    "results": {
        "_id": "519046ca-7ec4-4664-9bec-af50d825075a",
        "firstName": "sang",
        "lastName": "nguyen",
        "email": "sang@example.com",
        "phone": "0123456",
        "userName": "sang",
        "password": "123",
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1bmlxdWVfbmFtZSI6InNhbmciLCJuYmYiOjE1MjM4NDM2NzAsImV4cCI6MTUyNDQ0ODQ3MCwiaWF0IjoxNTIzODQzNjcwLCJpc3MiOiJodHRwOi8vbG9jYWxob3N0OjUwMTkxIiwiYXVkIjoiaHR0cDovL2xvY2FsaG9zdDo1MDE5MSJ9.E844zf9PJU6uxp27FXV5CNhQqxabLsu6TNUekrCE2BE"
    }
}
```
