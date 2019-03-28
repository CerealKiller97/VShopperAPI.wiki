# Accounts

<!-- START_2aec2942df5caa3ceb291b37cb3f8441 -->
## Get authenticated user&#039;s info

`GET api/accounts`

> Example request:

```bash
curl -X GET -G "http://localhost/api/accounts" 
```

```javascript
const url = new URL("http://localhost/api/accounts");

let headers = {
    "Accept": "application/json",
    "Content-Type": "application/json",
}

fetch(url, {
    method: "GET",
    headers: headers,
})
    .then(response => response.json())
    .then(json => console.log(json));
```

> Response (200):

```json
{
    "id": 6,
    "name": "Test Test",
    "email": "test@test.com",
    "address": "adress"
}
```
<!-- END_2aec2942df5caa3ceb291b37cb3f8441 -->

<!-- START_2e3bad94a1c50a2d03acc0ec870caefa -->
## Add new account

`POST api/accounts`

#### Body Parameters 
### **Content-Type** must be multipart/form-data!

Parameter              | Type    | Status     | Description                                |
---------------------- | ------- | ---------  | ------------------------------------------ |
 name                  | string  |  required  | Represents name of a account               |
 email                 | string  |  required  | Represents email of a account              |
 password              | string  |  required  | Represents password of a account           |
 password_confirmation | string  |  required  | Represents confirmed password of a account |
 address               | string  |  required  | Represents address of a account            |
 image                 | image   |  required  | Represents an image id of a account        |


> Example request:

```bash
curl -X POST "http://localhost/api/accounts" \
    -H "Content-Type: application/json" \
    -d '{"name":"OxUNk1IebJf6BswA","email":"0OPUxM69H1mS1tPS","password":"HirWRsyQK2IQ0Q9x","address":"z2mHzvKIRnUQmuIY","image":"fjTs7mtjUyEl9q6n"}'

```

```javascript
const url = new URL("http://localhost/api/accounts");

let headers = {
    "Content-Type": "application/json",
    "Accept": "application/json",
}

let body = {
    "name": "OxUNk1IebJf6BswA",
    "email": "0OPUxM69H1mS1tPS",
    "password": "HirWRsyQK2IQ0Q9x",
    "address": "z2mHzvKIRnUQmuIY",
    "image": "fjTs7mtjUyEl9q6n"
}

fetch(url, {
    method: "POST",
    headers: headers,
    body: body
})
    .then(response => response.json())
    .then(json => console.log(json));
```

> Example response (201):

```json
{
    "message": "Successfully registered!"
}
```
> Example response (500):

```json
{
    "error": "Server error please try again"
}
```

<!-- END_2e3bad94a1c50a2d03acc0ec870caefa -->

<!-- START_9b44b4cf3baf08caef7a0b0feb798b91 -->
## Get specific account info

> Example request:

```bash
curl -X GET -G "http://localhost/api/accounts/{account}" 
```

```javascript
const url = new URL("http://localhost/api/accounts/{account}");

    let params = {
            "id": "4",
        };
    Object.keys(params).forEach(key => url.searchParams.append(key, params[key]));

let headers = {
    "Accept": "application/json",
    "Content-Type": "application/json",
}

fetch(url, {
    method: "GET",
    headers: headers,
})
    .then(response => response.json())
    .then(json => console.log(json));
```

> Example response (200):

```json
{
    "id": 6,
    "name": "Test Test",
    "email": "test@test.com",
    "address": "adress"
}
```
> Example response (404):

```json
{
    "message": "Account not found"
}
```
> Example response (500):

```json
{
    "error": "Server error, plase try again"
}
```

### HTTP Request
`GET api/accounts/{account}`

#### Query Parameters

|Parameter| Type | Status    | Description              | 
|--------:|-----:| ---------:| ------------------------:| 
|    id   |  int |  required | The id of the account    |

<!-- END_9b44b4cf3baf08caef7a0b0feb798b91 -->

<!-- START_09355645fc0ffe74ed6131e59d16b75b -->
## Update the authenticated user&#039;s account

> Example request:

```bash
curl -X PUT "http://localhost/api/accounts/{account}" \
    -H "Content-Type: application/json" \
    -d '{"name":"QkEp6EtE7ZTcDCpI","address":"cvGT9doxYxhI6Tzf","image":"VivVZCIU8CnPWZf4"}'

```

```javascript
const url = new URL("http://localhost/api/accounts/{account}");

let headers = {
    "Content-Type": "application/json",
    "Accept": "application/json",
}

let body = {
    "name": "QkEp6EtE7ZTcDCpI",
    "address": "cvGT9doxYxhI6Tzf",
    "image": "VivVZCIU8CnPWZf4"
}

fetch(url, {
    method: "PUT",
    headers: headers,
    body: body
})
    .then(response => response.json())
    .then(json => console.log(json));
```

> Response (204) [No Content]


>  Response (500):

```json
{
    "error": "Server error, plase try again"
}
```

### HTTP Request
`PUT api/accounts/{account}`

`PATCH api/accounts/{account}`

#### Body Parameters

Parameter | Type     | Status     | Description
--------- | -------  | ---------- | --------------------------------- |
 name     | string   |  required  | Represents name of a account
 address  | string   |  required  | Represents address of a account
 image    | Formdata |  required  | Represents image file of a account

<!-- END_09355645fc0ffe74ed6131e59d16b75b -->

<!-- START_63ade56ead934b427331840fb76fdbae -->
## Deactivate authenticated user&#039;s account

> Example request:

```bash
curl -X DELETE "http://localhost/api/accounts/{account}" 
```

```javascript
const url = new URL("http://localhost/api/accounts/{account}");

let headers = {
    "Accept": "application/json",
    "Content-Type": "application/json",
}

fetch(url, {
    method: "DELETE",
    headers: headers,
})
    .then(response => response.json())
    .then(json => console.log(json));
```

> Example response (204):

```json
{}
```
> Example response (500):

```json
{
    "error": "Server error, plase try again"
}
```

### HTTP Request
`DELETE api/accounts/{account}`


<!-- END_63ade56ead934b427331840fb76fdbae -->

<!-- START_86e0ac5d4f8ce9853bc22fd08f2a0109 -->
## Display a listing of the resource.

> Example request:

```bash
curl -X GET -G "http://localhost/api/products" 
```

```javascript
const url = new URL("http://localhost/api/products");

let headers = {
    "Accept": "application/json",
    "Content-Type": "application/json",
}

fetch(url, {
    method: "GET",
    headers: headers,
})
    .then(response => response.json())
    .then(json => console.log(json));
```

> Example response (401):

```json
{
    "message": "Unauthenticated."
}
```