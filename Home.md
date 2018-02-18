gaucovka-sync
---------------

Default implementation of synchronization protocol used for synchronizing multiple players across the internet.


## Sync protocol

### Ping
Sent from server and client sends it back.
```json
{
  "type": "ping",
  "data": 18531810357
}
```


### Command Play
When sent from client, instructs server to tell all friends to start playing.

When sent from server, instructs client to immediately start playing.
```json
{
  "type": "play"
}
```

### Command Pause
When sent from client, instructs server to tell all friends to pause.

When sent from server, instructs client to immediately pause.
```json
{
  "type": "pause"
}
```

### Command Seek
When sent from client, instructs server to tell all friends to seek to specified time, wait for them to report they are ready to play (buffered) and automatically send play.

When sent from server, instructs client to immediately seek to specified time and pause.
```json
{
  "type": "seek",
  "time": 3547
}
```


### Client state update
Sent from client (client fields is optional) when local player state is changed.

Sent from server to report who is being waited for (when play command was issued for example).
```json
{
  "type": "state",
  "client": 1,
  "data": "buffering/ready/playing/paused/na"
}
```

### All clients latency
Sent from server periodically.
```json
{
  "type": "latency",
  "clients": [
    {"client": 1, "latency": 15},
    {"client": 2, "latency": 92},
    {"client": 3, "latency": 32}
  ]
}
```



### User join broadcast
Sent from server.
```json
{
  "type": "join",
  "client_id": 1,
  "client_name": "dobrakmato"
}
```

### User leave broadcast
Sent from server.
```json
{
  "type": "leave",
  "client_id": 1,
  "client_name": "dobrakmato"
}
```


### Couch file
Sent from server when current file is changed (broadcast).

Sent from client when changing current file.
```json
{
  "type": "file",
  "hash": "d77120d5530d1ea725b1373d6854db2014fe5b4a"
}
```

### Disable UI / Sync coming
Sent from server when client UI should be disabled because action will be (in next 5 seconds) synchronously executed.
```json
{
  "type": "freeze"
}
```