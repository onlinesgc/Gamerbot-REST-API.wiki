# User API

### api.sgc.se/public_api/user/:userid GET

Get public information about users in SGC.

Parms:
* userid - write the Discord user ID you want information from

Example Payload: 
```json
{
    "userID": "249653220534779905",
    "xp": 154,
    "level": 41,
    "colorHexCode": "#f5a9a4",
    "profileFrame": "11",
    "frames": [
        "2",
        "0"
    ]
}
```

Example URL: https://api.sgc.se/public_api/user/249653220534779905