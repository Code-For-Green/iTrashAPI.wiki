# Welcome to the iTrashAPI wiki!
## Content Type: application/json
## Request Type: GET


### /login
Request:
```yaml
{
    "Login": String, 
    "Password": String 
}
```

Responce:
```yaml
{
    "Token": String
    "Expiration": Int
}
```
