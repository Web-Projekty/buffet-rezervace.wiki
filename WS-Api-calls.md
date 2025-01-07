## Create order

### Query parameters

```json
{"requestType":"createOrder","token":"string", "items": ["itemId array"], "startTime":"hh:mm", "endTime":"hh:mm", "pickUpDate":"yyyy-mm-dd", "paymentMethod":"enum('credits', 'cash', 'thePay')"}}
```

### Response success

```json
{"status":"success","payload":{"msg":"string"}}
```

### Response failed

```json
{"status":"failed","payload":{"msg":"string"}}
```
