When calling a method not on this list through WS it will be redirected at the mail REST api i.e: [api docs](https://gitlab.spseplzen.cz/studentske-projekty/projekty-2024-2025/mtp6/skolni-bufet-online-objednavky/-/wikis/Api-calls)

## Subscribe

### Query parameters

```json
{"requestType":"subscribe","token":"string"}
```

### Response success

```json
{"status":"success","payload":{"msg":"string"}}
{"status":"success","payload":{"itemsCount":"number","data":[{"userId":"number","status":"enum('sent','preparing','waiting','done','storno','cancelled')","pickupDate":"2025-01-01T00:00:00.000000Z","items":["itemId array"],"startTime":"hh:mm:ss","endTime":"hh:mm:ss","pickUpId":"number(max 4 digits)","paymentMethod":"enum('credits', 'cash', 'thePay')"}]}}
```

### Response failed

```json
{"status":"failed","payload":{"msg":"string"}}
```

## Subscribe

### Query parameters

```json
{"requestType":"subscribe","token":"string"}
```

### Response success

```json
{"status":"success","payload":{"msg":"string"}}
{"status":"success","payload":{"itemsCount":"number","data":[{"userId":"number","status":"enum('sent','preparing','waiting','done','storno','cancelled')","pickupDate":"2025-01-01T00:00:00.000000Z","items":["itemId array"],"startTime":"hh:mm:ss","endTime":"hh:mm:ss","pickUpId":"number(max 4 digits)","paymentMethod":"enum('credits', 'cash', 'thePay')"}]}}
```

### Response failed

```json
{"status":"failed","payload":{"msg":"string"}}
```
