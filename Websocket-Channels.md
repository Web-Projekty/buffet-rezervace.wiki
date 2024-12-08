# KDS ```(ws://<host>/kds)```

## Subscribe

Subcribes to all future events

### Query parameters

```json
{"requestType":"subscribe","token":"string"}
```

### Response success

```json
{"status":"success","payload":{"msg":"Subscribed successfully"}}
```

### Response failed

```json
{"status":"failed","payload":{"msg":"string"}}
```
