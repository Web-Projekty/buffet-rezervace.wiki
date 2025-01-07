## When calling a method not on this list through WS it will be redirected at the mail REST api i.e: [api docs](https://gitlab.spseplzen.cz/studentske-projekty/projekty-2024-2025/mtp6/skolni-bufet-online-objednavky/-/wikis/Api-calls)

## Subscribe

### Query parameters

```json
{"requestType":"subscribe","token":"string"}
```

### Response success

```json
{"status":"success","payload":{"msg":"string"}}
{"status":"success","payload":{"itemsCount":54,"data":[{"userId":27,"status":"sent","pickupDate":"2025-01-01T00:00:00.000000Z","items":"[2,5,10]","startTime":"09:00:00","endTime":"09:05:00","pickUpId":"005","paymentMethod":"thePay"}]}}
```

### Response failed

```json
{"status":"failed","payload":{"msg":"string"}}
```
