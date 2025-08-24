# Starting With API

**Lets Start with Simple cURL request:**

```
curl -X POST http://localhost:3000/api/register \
  -H "Content-Type: application/json" \
  -d '{
    "username": "admin",
    "password": "admin"
  }'
```

That request Will be Create your Account!


For login just do:
```
curl -X POST http://localhost:3000/api/login \
  -H "Content-Type: application/json" \
  -d '{
    "username": "admin",
    "password": "admin"
  }'
```

You will Get a User token! Save it because Without token you can't send messages, send files and etc.