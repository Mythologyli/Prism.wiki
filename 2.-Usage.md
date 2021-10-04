Place prism.py, prism_config.json and prism folder in your server folder (contains server.jar).

### Python

To use Prism, a [Python](https://www.python.org/) environment is needed. Python 3.8+ is recommended.

You can use pip to install the required packages. Simply use `pip install -r requirements.txt`.

### Config

Before running Prism, you need to edit the prism_config.json file.

```
{
    "level": "DEBUG", # Log level. DEBUG or INFO
    "shell": {
        "start_cmd": "start.sh", # You can directly type the command, or make a script (./start.sh or start.bat)
        "stop_cmd": "stop", # Command to stop the server
        "read_encoding": "utf-8", # The encoding of console output
        "write_encoding": "utf-8" # The encoding of console input
    },
    "api": {
        "address": "127.0.0.1", # The IP address for API server to listen on
        "port": 8520, # API Port
        "tag": "rpg_server" # Server tag, contained in API response
    },
    "webhook": {
        "url": "http://example.com:8080/", # Webhook url to post event message
        "tag": "rpg_server", # Server tag, contained in webhook message
        "event": {
            "ServerStart": true, # Send ServerStart event or not
            "ServerStop": true,
            "PlayerJoin": true,
            "PlayerQuit": true,
            "PlayerChat": true,
            "PlayerAdvancement": true
        }
    }
}
```

### Run Prism

`py prism.py` or `python3 prism.py`.