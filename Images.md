# Upload Image
POST : {{domain}}/api/users/:userID/images
### Header : {{token}}
### Content-Type : application/x-www-form-urlencoded
### Body : file
### Result:
```
{
    "success": true,
    "message": "Upload image succeed",
    "results": {
        "url": "http://sixfinancialbox.azurewebsites.net/201805071317446368_download.jpg"
    }
}
```

