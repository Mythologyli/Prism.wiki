### /

| Address | / |
| ---- | ---- |
| Method | GET |

Response (JSON):

```
{
    "status": 200,
    "msg": "success",
    "data": {
        "tag": "rpg_server"
    }
}
```

### /cmd

| Address | /cmd |
| ---- | ---- |
| Method | POST |

Request (JSON):
```
{
    "cmd": "list", # The command you want to issue
    "num": 1, # How many lines the command returns
    "wait_time": 1 # Seconds you want to wait after command executed. When set to 0 you cannot get the return of the command
}
```

Response (JSON):

+ Empty cmd:


```
{
    "status": 400,
    "msg": "no cmd",
    "data": {
        "tag": "rpg_server"
    }
}
```

+ Server not running:


```
{
    "status": 406,
    "msg": "game stop",
    "data": {
        "tag": "rpg_server"
    }
}
```

+ Succuess:


```
{
    "status": 200,
    "msg": "success",
    "data": {
        "tag": "rpg_server",
        "list": "[23:29:32 INFO]: There are 0 of a max of 20 players online:"
    }
}
```