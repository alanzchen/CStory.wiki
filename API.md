# Initialization

## Request
To get started, you need to request for a session. Suppose the server is running on the local machine at port `8080`, and you want to start a session with the story id `silent_night`:

For example, 

```shell
## Initiate Session
curl -X "POST" "http://127.0.0.1:8080/start" \
     -H "Content-Type: application/json; charset=utf-8" \
     -d $'{
  "callback": "requestb.in",
  "endpoint": "/xllgnoxl",
  "story_id": "silent_night"
}'
```

or in Python:

```python
# Install the Python Requests library:
# `pip install requests`

import requests
import json


def send_request():
    # Initiate Session
    # POST http://127.0.0.1:8080/start

    try:
        response = requests.post(
            url="http://127.0.0.1:8080/start",
            headers={
                "Content-Type": "application/json; charset=utf-8",
            },
            data=json.dumps({
                "callback": "requestb.in",
                "endpoint": "/xllgnoxl",
                "story_id": "silent_night"
            })
        )
        print('Response HTTP Status Code: {status_code}'.format(
            status_code=response.status_code))
        print('Response HTTP Response Body: {content}'.format(
            content=response.content))
    except requests.exceptions.RequestException:
        print('HTTP Request failed')
```

## Sample Response

A valid response from the server will be in JSON.

```json
{
  "scenario": "start",
  "session_id": "1493989706",
  "status": {},
  "story_id": "silent_night"
}
```

You should write the ```session_id``` somewhere when you will be dealing with several sessions on a single callback address.


# Messages from Server

The server will call the ```callback``` address in order to send messages to the client. Specifically, it will send messages in the following schema:

## Regular Messages
```json

{
  "content": "我们被尖锐的雷达警报声惊醒？”",
  "scenario_id": "start",
  "session_id": "1494495756",
  "choice": false
}

```

## Choice Messages

```json
{
  "choices": {
    "not_poem": "没有这首诗吧？",
    "whos_this": "唔……是谁？"
  },
  "session_id": "1494496310",
  "choice": true,
  "content": "",
  "scenario_id": "start"
}
```

# Choose a Reply (from Client)

The client should send the choice back to the server by calling the ```/json``` endpoint on the sever.

```json
{
  "session_id": "1494495917",
  "choice": "not_poem"
}
```