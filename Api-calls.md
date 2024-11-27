## Failed calls

### Missing query parameter

```json
{"status":"failed","payload":{"msg":"Some or all of the request keys have been left undefined"}}
```

## Login

Logs in the user and retruns user data

### Query parameters

```json
{"requestType":"login","username":"<string>","password":"<string>"}
```

### Response success

```json
{"status":"success","payload":{"token":"<token>","username":"<>","isAdmin":<bool>,"fullName":"Eduard Jonáš","email":"jonase@spseplzen.cz","class":"2.Y","msg":"Logged in successfully"}}
```

### Response failed

```json
{"success":false,"debug":"<string> msg"}
```

## Register

Registers a new user

### Query parameters

```json
{"requestType":"register","username":"<string>","password":"<string>"}
```

### Response success

```json
{"success":true,"debug":"<string> msg"}
```

### Response failed

```json
{"success":false,"debug":"<string> msg"}
```

## Verify

Verifies token validity

### Query parameters

```json
{"requestType":"verify"}
```

### Response success

```json
{"success":true,"debug":"<string> msg"}
```

### Response failed

```json
{"success":false,"debug":"<string> msg"}
```

## Get orders

Verifies token validity

### Query parameters

```json
{"requestType":"getOrders","date":"<date>"}
```

### Response success

```json
{"success":true,"comming_soon":"<string> idk"}
```

### Response failed

```json
{"success":false,"debug":"<string> msg"}
```
