# Brands

### HTTP Request
`GET api/brands`

#### Body Parameters

Parameter | Type | Status | Description
--------- | ------- | ------- | ------- | -----------
    name | string |  optional  | optional The name of the brand.
    perPage | integer |  optional  | optional Total number of brands per page.
    page | integer |  optional  | Parameter page represents that page you want to see brands.

<!-- END_49314ee162f7e839596684af0fed40e9 -->

<!-- START_745f1520c22769b1767899facf665d2b -->
## Add a new brand.

> Example request:

```bash
curl -X POST "http://localhost/api/brands" \
    -H "Content-Type: application/json" \
    -d '{"name":"d8piTKrFsYWPK6c5"}'

```

```javascript
const url = new URL("http://localhost/api/brands");

let headers = {
    "Content-Type": "application/json",
    "Accept": "application/json",
}

let body = {
    "name": "d8piTKrFsYWPK6c5"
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
    "message": "Successfully added new brand."
}
```
> Example response (500):

```json
{
    "error": "Server error please try again."
}
```

### HTTP Request
`POST api/brands`

#### Body Parameters

Parameter | Type | Status | Description
--------- | ------- | ------- | ------- | -----------
    name | string |  required  | Represents name of brand

<!-- END_745f1520c22769b1767899facf665d2b -->

<!-- START_d6817829cfe616a73d4ac4da93453508 -->
## Get the specified brand.

> Example request:

```bash
curl -X GET -G "http://localhost/api/brands/{brand}" 
```

```javascript
const url = new URL("http://localhost/api/brands/{brand}");

    let params = {
            "id": "JGTJIBCeBKGwJ7Vl",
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
    "id": 1,
    "name": "Brand name"
}
```
> Example response (404):

```json
{
    "error": "Brand not found"
}
```

### HTTP Request
`GET api/brands/{brand}`

#### Query Parameters

Parameter | Status | Description
--------- | ------- | ------- | -----------
    id |  required  | The id of the brand

<!-- END_d6817829cfe616a73d4ac4da93453508 -->

<!-- START_042c9bfce86a99d5c778f8e02c29a5d7 -->
## Update a specific brand.

> Example request:

```bash
curl -X PUT "http://localhost/api/brands/{brand}" \
    -H "Content-Type: application/json" \
    -d '{"name":"gV46qJAagsyzXKTt"}'

```

```javascript
const url = new URL("http://localhost/api/brands/{brand}");

    let params = {
            "id": "tq42O5auvwmeSNsr",
        };
    Object.keys(params).forEach(key => url.searchParams.append(key, params[key]));

let headers = {
    "Content-Type": "application/json",
    "Accept": "application/json",
}

let body = {
    "name": "gV46qJAagsyzXKTt"
}

fetch(url, {
    method: "PUT",
    headers: headers,
    body: body
})
    .then(response => response.json())
    .then(json => console.log(json));
```

> Example response (204):

```json
[]
```
> Example response (404):

```json
{
    "error": "Brand not found"
}
```
> Example response (500):

```json
{
    "error": "Server error please try again."
}
```

### HTTP Request
`PUT api/brands/{brand}`

`PATCH api/brands/{brand}`

#### Body Parameters

Parameter | Type | Status | Description
--------- | ------- | ------- | ------- | -----------
    name | string |  required  | Represents name of brand
#### Query Parameters

Parameter | Status | Description
--------- | ------- | ------- | -----------
    id |  required  | The id of the brand

<!-- END_042c9bfce86a99d5c778f8e02c29a5d7 -->

<!-- START_6bc624c1de327f8a14d11df082f18630 -->
## Delete a specific brand.

> Example request:

```bash
curl -X DELETE "http://localhost/api/brands/{brand}" 
```

```javascript
const url = new URL("http://localhost/api/brands/{brand}");

    let params = {
            "id": "CFHNiu2wcTIkpk8N",
        };
    Object.keys(params).forEach(key => url.searchParams.append(key, params[key]));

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
[]
```
> Example response (404):

```json
{
    "error": "Brand not found"
}
```
> Example response (500):

```json
{
    "error": "Server error please try again."
}
```

### HTTP Request
`DELETE api/brands/{brand}`

#### Query Parameters

Parameter | Status | Description
--------- | ------- | ------- | -----------
    id |  required  | The id of the brand

<!-- END_6bc624c1de327f8a14d11df082f18630 -->

<!-- START_007018a8a9f15c2d47fcb105431ffeee -->
## Display a listing of the resource.

> Example request:

```bash
curl -X GET -G "http://localhost/api/groups" 
```

```javascript
const url = new URL("http://localhost/api/groups");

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
