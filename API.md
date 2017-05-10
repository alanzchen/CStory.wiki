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