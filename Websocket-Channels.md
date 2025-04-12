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

# Events

### UpdateOrder
```json
{"eventType":"updateOrder","payload":{"id":4252,"userId":47,"status":"done","dateCreated":"2025-01-17T07:48:19.000000Z","pickupDate":"2025-01-17T00:00:00.000000Z","items":[{"id":3,"quantity":1,"variants":[]},{"id":5,"quantity":1,"variants":[]}],"startTime":"11:10:00","endTime":"11:15:00","pickUpId":"030","paymentId":144}}
```

### CreateOrder

```json
{"eventType":"createOrder","payload":{"userId":6,"status":"sent","pickupDate":"2025-01-22T00:00:00.000000Z","items":[{"id":1,"quantity":1,"variants":[]}],"paymentId":143,"startTime":"09:00","endTime":"09:05","pickUpId":"229","dateCreated":"2025-01-17T07:43:09.000000Z","id":4251,"url":"https:\/\/demo.gate.thepay.cz\/9464f247591ed59dae3d4228de560e4b7d8a661789debc8d7ee249c62c9a678a\/pay"}}
```
