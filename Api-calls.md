# Api calls

## Failed call

## General failed call

```json
{"status":"failed","payload":{"msg":"Error msg"}}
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

## Get menu

Queries items for menu

### Query parameters

```json
{"requestType":"getMenu","page - optional":"number","itemsCount - optional":"number"}
```

### Response success

```json
{"status":"success","payload":{"data":[{"id":"number","name":"string","price":"number","description":"string","image":"url","allergens":[{"id":"number","name":"string","description":"string"}],"variants":[{"id":"number","name":"string","addedPrice":"number","isExclusive":"bool"}]}],"itemsCount":"number"}}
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

## Get Orders

Returns user orders based on user token (admin accounts get all orders)

### Query parameters

```json
{"requestType":"getOrders","token":"string","idKDS - optional tag with KDS filter":"bool"}

```

### Response success

```json
{"status":"success","payload":{"orders":[{"id":"number","userId":"number","status":"enum('pending', 'pickedup', 'notpickedup')","date":"date(YYYY-MM-DD HH:MM:SS)","pickupDate":"date(YYYY-MM-DD)","items":"json array in string([number,number])","startTime":"hh:mm","endTime":"hh:mm","pickUpId":"number","paymentMethod":"enum(wip)"}]}}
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

## Generate Temporary table

### Query parameters

```json
{"requestType":"generateTemp","token":"string"}}
```

### Response success

```json
{"status":"success","msg":"string"}
```

## Get order time table

### Query parameters

```json
{"requestType":"getOrderTimeTable","token":"string"}
```

### Response success

```json
{"status":"success","payload":{"msg":"string"}}
{"status":"success","payload":{"data":{"yyy-mm-dd":{"hh:mm":[{"id":"number","start":"hh:mm:ss","end":"hh:mm:ss","available":"bool"}]}}}}
```

## Create order

### Query parameters

```json
{"requestType":"createOrder","token":"string", "items": [{"id":"number", "quantity":"number","variants":["id - number", "id - number"]}], "startTime":"hh:mm", "endTime":"hh:mm", "pickUpDate":"yyyy-mm-dd", "paymentMethod":"enum('credits', 'cash', 'thePay')","useCredits":"bool"}
```

### Response success

```json
{"status":"success","payload":{"msg":"string"}}
```

## Update order

### Query parameters

```json
{"requestType":"updateOrder","token":"string", "orderId":"number", "items - optional": ["itemId array"], "startTime - optional":"hh:mm", "endTime - optional":"hh:mm", "pickUpDate - optional":"yyyy-mm-dd", "paymentMethod - optional":"enum('credits', 'cash', 'thePay')"}
```

### Response success

```json
{"status":"success","payload":{"msg":"string"}}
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

## Update password

### Query parameters

```json
{"requestType":"updatePassword","token":"string","password":"string","newPassword":"string"}
```

## Verify password

### Query parameters

```json
{"requestType":"verifyPassword","password":"string","token":"JWT"}
```

### Response success

```json
{"status":"success","payload":{"msg":"string"}}
```

## Update item

### Query parameters

```json
{"requestType":"updateItem","token":"string","itemId":"number","item param - optional":"value", "variants":[{"name":"string","addedPrice":"number","isExclusive":"boolean"}]}
```

### Response success

```json
{"status":"success","payload":{"msg":"string"}}
```

## Create item

### Query parameters

```json
{"requestType":"createItem","token":"string","all item parameters - mandatory":"value","variants":[{"name":"string","addedPrice":"number","isExclusive":"bool"}]}
```

### Response success

```json
{"status":"success","payload":{"msg":"string", "newId":"number"}}
```
## Remove item

### Query parameters

```json
{"requestType":"removeItem","token":"string","itemId":"number"}
```


## Create Variant

### Query parameters

```json
{"requestType":"createVariant","token":"string","name":"string","itemId":"number","addedPrice":"number","isExclusive":"boolean"}
```

## Update Variant

### Query parameters

```json
{"requestType":"updateVariant","token":"string","name":"string","itemId":"number","addedPrice":"number","isExclusive":"boolean","variantId":"number"} 
```

## Remove Variant

### Query parameters

```json
{"requestType":"removeVariant","token":"string","variantId":"number"}
```

## Create category

### Query parameters

```json
{"requestType":"createCategory","token":"string","name":"string","description":"string"}
```

### Response success

```json
{"status":"success","payload":{"msg":"string", "newId":"number"}}
```

## Update category

### Query parameters

```json
{"requestType":"updateCategory","token":"string","categoryId":"number","name-optional":"string","description-optional":"string"}
```
## Update payment

### Query parameters

```json
{"requestType":"updatePayment","token":"string","type":"cash","paymentId":"number"}
```

helpfull ai command:
change set values for string representations of date types for example: "itemId":2 -> "itemId":"number"
