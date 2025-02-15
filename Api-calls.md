## Failed calls

### Missing query parameter

```json
{"status":"failed","payload":{"msg":"Some or all of the request keys have been left undefined"}}
```

## Login

Logs in the user and retruns user data

### Query parameters

```json
{"requestType":"login","username":"string","password":"string"}
```

### Response success

```json
{"status":"success","payload":{"token":"string","username":"string","isAdmin":"bool","fullName":"string","email":"string","class":"string","msg":"Logged in successfully"}}
```

### Response failed

```json
{"status":"failed","payload":{"msg":"string"}}
```

## Register

Registers a new user

### Query parameters

```json
{"requestType":"register","username":"string","password":"string","tel":"string","fullName":"string","email":"string"}
```

### Response success

```json
{"status":"success","payload":{"msg":"Registered successfully"}}
```

### Response failed

```json
{"status":"failed","payload":{"msg":"string"}}
```

## Verify

Verifies token validity

### Query parameters

```json
{"requestType":"verify","token":"string"}
```

### Response success

```json
{"status":"success","payload":{"newToken":"string","msg":"Token verified succesfully"}}
```

### Response failed

```json
{"status":"failed","payload":{"msg":"string"}}
```

## Get menu

Queries items for menu

### Query parameters

```json
{"requestType":"getMenu","page - optional":"number","itemsCount - optional":"number"}
```

### Response success

```json
{"status":"success","payload":{"data":[{"id":"number","name":"string","price":"number","description":"string","image":"url","allergens":[{"id":"number","name":"string","description":"string"}]}],"itemsCount":"number"}}
```

### Response failed

```json
{"status":"failed","payload":{"msg":"string"}}
```

## Is admin

Returns the admin value based on the user token

### Query parameters

```json
{"requestType":"isAdmin","token":"string"}
```

### Response success

```json
{"status":"success","payload":{"isAdmin":"bool"}}
```

### Response failed

```json
{"status":"failed","payload":{"msg":"string"}}
```

## Get Orders

Returns user orders based on user token (admin accounts get all orders)

### Query parameters

```json
{"requestType":"getOrders","token":"string","idKDS - optional tag with KDS filter":"bool"}

```

### Response success

```json
{"status":"success","payload":{"orders":[{"id":"number","userId":"number","status":"enum('pending', 'pickedup', 'notpickedup')","date":"date(YYYY-MM-DD HH:MM:SS)","pickupDate":"date(YYYY-MM-DD)","items":"json array in string([number,number])","startTime":"hh:mm","endTime":"hh:mm","pickUpId":"number","paymentMethod":"enum(wip)}]}}
```

### Response failed

```json
{"status":"failed","payload":{"msg":"string"}}
```

## Generate Timeslots

### Query parameters

```json
{"requestType":"generateTimeslots","token":"string","startTime":"hh:mm","endTime":"hh:mm","limit":"number","interval":"number","clear":"bool"}}
```

### Response success

```json
{"status":"failed","payload":{"msg":"string"}}
```

### Response failed

```json
{"status":"failed","payload":{"msg":"string"}}
```


## Generate Temporary table

### Query parameters

```json
{"requestType":"generateTemp","token":"string"}}
```

### Response success

```json
{"status":"success","msg":"string"}
```

### Response failed

```json
{"status":"failed","payload":{"msg":"string"}}
```

## Get order time table

### Query parameters

```json
{"requestType":"getOrderTimeTable","token":"string"}}
```

### Response success

```json
{"status":"success","payload":{"msg":"string"}}
{"status":"success","payload":{"data":{"yyy-mm-dd":{"hh:mm":[{"id":"number","start":"hh:mm:ss","end":"hh:mm:ss","available":"bool"}]}}}}
```

### Response failed

```json
{"status":"failed","payload":{"msg":"string"}}
```


## Create order

### Query parameters

```json
{"requestType":"createOrder","token":"string", "items": ["itemId array"], "startTime":"hh:mm", "endTime":"hh:mm", "pickUpDate":"yyyy-mm-dd", "paymentMethod":"enum('credits', 'cash', 'thePay')","useCredits: "bool"}}
```

### Response success

```json
{"status":"success","payload":{"msg":"string"}}
```

### Response failed

```json
{"status":"failed","payload":{"msg":"string"}}
```

## Update order

### Query parameters

```json
{"requestType":"updateOrder","token":"string", "orderId":"number", "items - optional": ["itemId array"], "startTime - optional":"hh:mm", "endTime - optional":"hh:mm", "pickUpDate - optional":"yyyy-mm-dd", "paymentMethod - optional":"enum('credits', 'cash', 'thePay')"}}
```

### Response success

```json
{"status":"success","payload":{"msg":"string"}}
```

### Response failed

```json
{"status":"failed","payload":{"msg":"string"}}
```

## Update user

### Query parameters

```json
{"requestType":"updateUser","token":"string", "tel - optional":"string", "fullName - optional":"string", "email - optional":"string"}
```

### Response success

```json
{"status":"success","payload":{"msg":"string"}}
```

### Response failed

```json
{"status":"failed","payload":{"msg":"string"}}
```

## Update password

### Query parameters

```json
{"requestType":"updatePassword","token":"string","password":"string","newPassword":"string"}
```

### Response success

```json
{"status":"success","payload":{"msg":"string"}}
```

### Response failed

```json
{"status":"failed","payload":{"msg":"string"}}
```
## Update item

### Query parameters

```json
{"requestType":"updateItem","token":"string","itemId":"number","item param - optional":"value"}
```

### Response success

```json
{"status":"success","payload":{"msg":"string"}}
```

### Response failed

```json
{"status":"failed","payload":{"msg":"string"}}
```
## Create item

### Query parameters

```json
{"requestType":"updateItem","token":"string","all item parameters - mandatory":"value"}
```

### Response success

```json
{"status":"success","payload":{"msg":"string"}}
```

### Response failed

```json
{"status":"failed","payload":{"msg":"string"}}
```
