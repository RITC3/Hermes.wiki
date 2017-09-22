Here lies the documentation for the REST API endpoints used for team data.

## Creating Teams
Creates a new team given a name.

### Request
```
POST /api/data/team/create HTTP/1.1
X-Hermes-Auth: <API Key>
Content-Type: application/x-www-form-urlencoded; charset=utf-8
Host: localhost:8080
Connection: close
User-Agent: Paw/3.1.2 (Macintosh; OS X/10.12.5) GCDHTTPRequest
Content-Length: 18

name=random+name+2
```

### Response
```
HTTP/1.0 200 OK
Content-Type: application/json
Content-Length: 34
Server: Werkzeug/0.12.2 Python/3.6.1
Date: Fri, 14 Jul 2017 20:22:10 GMT

{
  "id": 4, 
  "success": true
}
```

## Listing Teams
Returns a JSON object with the ID, name, and score of every team.

### Request
```
GET /api/data/team/list HTTP/1.1
X-Hermes-Auth: <API Key>
Host: localhost:8080
Connection: close
User-Agent: Paw/3.1.4 (Macintosh; OS X/10.12.6) GCDHTTPRequest

```

### Response
```
HTTP/1.0 200 OK
Content-Type: application/json
Content-Length: 331
Server: Werkzeug/0.12.2 Python/3.6.1
Date: Fri, 22 Sep 2017 19:07:37 GMT

{
  "teams": [
    {
      "id": 1, 
      "name": "Test Team 1", 
      "score": 0
    }, 
    {
      "id": 2, 
      "name": "Test Team 2", 
      "score": 0
    },

    ...
  ]
}
```