# Create User
Post :  {{domain}}/api/users
```
{
	"firstName" : "Nguyen",
	"lastName" : "Sang5",
	"email" : "sang2@example.com",
	"phone" : "0123456789",
	"username" : "sangnguyen5",
	"password" : "123",
        "avatarUrl" : ""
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
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1bmlxdWVfbmFtZSI6InNhbmduZ3V5ZW41IiwibmJmIjoxNTI0MDIxODI1LCJleHAiOjE1MjQ2MjY2MjUsImlhdCI6MTUyNDAyMTgyNSwiaXNzIjoiaHR0cDovL2xvY2FsaG9zdDo1MDE5MSIsImF1ZCI6Imh0dHA6Ly9sb2NhbGhvc3Q6NTAxOTEifQ.jbGLHkmLntfgd3KJ95Uj-MWf_-X3KWAlgn4_DKUuoQg",
       "avatarUrl" : ""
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
# Update User
PUT : {{domain}}/api/users/:userID
### Header : {{token}}
### Body: 
```
{
	"firstName": "nhat",
    "lastName": "def",
    "email": "an@asd",
    "phone": 1234560,
    "password": "abcd",
    "avatarUrl": "http://sixfinancialbox.azurewebsites.net/201805071317446368_download.jpg"
}
```
### Result : 
```
{
    "success": true,
    "message": "Update user succeed",
    "results": {
        "_id": "f2e399ff-95a1-4b4b-a7f4-c2bc12aadfdd",
        "firstName": "nhat",
        "lastName": "def",
        "email": "an@asd",
        "phone": "1234560",
        "userName": "nhat",
        "password": "abcd",
        "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9.eyJ1bmlxdWVfbmFtZSI6Im5oYXQiLCJuYmYiOjE1MjUxNzQ3NjYsImV4cCI6MTUyNTc3OTU2NiwiaWF0IjoxNTI1MTc0NzY2LCJpc3MiOiJodHRwOi8vbG9jYWxob3N0OjUwMTkxIiwiYXVkIjoiaHR0cDovL2xvY2FsaG9zdDo1MDE5MSJ9.Iy38PfNSLjFMQo7YthPZrHRiMCdRWeNvwHKTuNAig28",
        "avatarUrl": "http://sixfinancialbox.azurewebsites.net/201805071317446368_download.jpg"
    }
}
```


# Login
Post : {{domain}}/api/users/login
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
