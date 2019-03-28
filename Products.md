# Products

### Get all products
`GET api/products`

**Query parameters**

|Parameter | Type    | Status |       Description             |
|---------:|--------:|-------:|-------------------------------|
| perPage  | int     |optional| Amount of products per page   |
| page     | int     |optional| Get products from wanted page |
| name     | string  |optional| Search products by name       |

> Response (200):

```json
{
  "data": [
    {
      "id": 6,
      "name": "Thrust tastatura",
      "description": "Komp iz 2012",
      "brand": "Thrust",
      "storages": [
        {
          "type": "hangar",
          "address": "Hangar Luka",
          "quantity": 150,
          "unit": "pc."
        }
      ],
      "price": 12200,
      "discount": null,
      "categories": [
        {
          "id": 3,
          "name": "Hardware"
        }
      ],
      "images": [
        {
          "id": 6,
          "src": "images\/1553726063wilson3x3.jpeg"
        },
        {
          "id": 7,
          "src": "images\/1553726063images.jpeg"
        }
      ]
    },
    {
      "id": 7,
      "name": "Xiaomi Mi A1",
      "description": "Xiaomi Mi A1 telefon",
      "brand": "Thrust",
      "storages": [],
      "price": 20000,
      "discount": null,
      "categories": [
        {
          "id": 1,
          "name": "Phones"
        },
        {
          "id": 3,
          "name": "Hardware"
        },
        {
          "id": 4,
          "name": "Software"
        }
      ],
      "images": []
    },
    {
      "id": 8,
      "name": "Xiaomi Mi A2",
      "description": "Xiaomi Mi A2 telefon",
      "brand": "Thrust",
      "storages": [],
      "price": 63000,
      "discount": null,
      "categories": [
        {
          "id": 1,
          "name": "Phones"
        },
        {
          "id": 3,
          "name": "Hardware"
        },
        {
          "id": 4,
          "name": "Software"
        }
      ],
      "images": []
    }
  ],
  "total": 3,
  "currentPage": 1
}

<!-- END_86e0ac5d4f8ce9853bc22fd08f2a0109 -->

<!-- START_05b4383f00fd57c4828a831e7057e920 -->
## Store a newly created resource in storage.

> Example request:

### Add new product
`POST api/products`

<!-- END_05b4383f00fd57c4828a831e7057e920 -->

<!-- START_a285e63bc2d1a5b9428ae9aed745c779 -->
## Display the specified resource.

> Example request:

```javascript
const url = new URL("http://localhost/api/products/{product}");

let headers = {
    "Accept": "application/json",
    "Content-Type": "application/json",
}

fetch(url, {
    method: "POST",
    headers: headers,
    body: { data } 
})
    .then(response => response.json())
    .then(json => console.log(json));
```



> Response (401):

```json
{
    "message": "Unauthenticated."
}
```

### Get all product's details
`GET api/products/{product}`


|Parameter|Type  |  Status   |      Description            |
|--------:|-----:|----------:|----------------------------:|
| id      | int  |optional   | Represents an id of product |

<!-- END_a285e63bc2d1a5b9428ae9aed745c779 -->

<!-- START_b7842ce7893c09eb3c53713f82c2e12d -->
## Update the specified resource in storage.

> Example request:

```bash
curl -X PUT "http://localhost/api/products/{product}" 
```

```javascript
const url = new URL("http://localhost/api/products/{product}");

let headers = {
    "Accept": "application/json",
    "Content-Type": "application/json",
}

fetch(url, {
    method: "PUT",
    headers: headers,
})
    .then(response => response.json())
    .then(json => console.log(json));
```


### HTTP Request
`PUT api/products/{product}`

`PATCH api/products/{product}`


<!-- END_b7842ce7893c09eb3c53713f82c2e12d -->

<!-- START_1d809ca5e8b10fa7fdc75d04506a55ea -->
## Remove the specified resource from storage.

> Example request:

```bash
curl -X DELETE "http://localhost/api/products/{product}" 
```

```javascript
const url = new URL("http://localhost/api/products/{product}");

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


### HTTP Request
`DELETE api/products/{product}`


<!-- END_1d809ca5e8b10fa7fdc75d04506a55ea -->

<!-- START_109013899e0bc43247b0f00b67f889cf -->
## Get all categories for authenticated user. There are some default categories. Default per page is 50

@queryParam name string optional The name of the categories.

> Example request:

```bash
curl -X GET -G "http://localhost/api/categories" 
```

```javascript
const url = new URL("http://localhost/api/categories");

    let params = {
            "perPage": "11",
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

> Example response (401):

```json
{
    "message": "Unauthenticated."
}
```