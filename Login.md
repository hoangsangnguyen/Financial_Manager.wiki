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