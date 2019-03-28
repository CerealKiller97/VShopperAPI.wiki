# Products

### Get all products

***

[**ROUTE**] `GET api/products`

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
```
<!-- END_a285e63bc2d1a5b9428ae9aed745c779 -->

<!-- START_b7842ce7893c09eb3c53713f82c2e12d -->

### Add new product
---
[**ROUTE**] `POST api/products`

**Body parameters**

|Parameter         | Type    | Status    |       Description                               |
|-----------------:|--------:|----------:|-------------------------------------------------|
| unit_id          | int     | required  | Represent an unit (kg,pc.)                      |
| vendor_id        | int     | required  | Represent an vendor (that delivers product)     |
| product_type_id  | int     | required  | Represents product type (physical, digital)     |
| name             | string  | required  | Represents product name                         |
| description      | string  | required  | Represents product description                  |
| categories       | array   | required  | Represents array of category id's               |


> Response (201):

```json
{
  "message": "Successfully added new product"
}
```
> Response (404): **(multiple scenarios)**
```json

  #1 {
   "error: "Unit not found"
  }

```
```json
  #2 {
    "error": "Brand not found"
  }
```
```json
#3 {
  "error": "Vendor not found"
}
```

```json
#4 {
  "error: "Product type not found"
}

```

> Response (409):
```json
  "error": "One or more categories doesn't exist"
```

### Get all product's details
---
[**ROUTE**] `GET api/products/{id}`


|Parameter|Type  |  Status   |      Description            |
|--------:|-----:|----------:|----------------------------:|
| id      | int  | required  | Represents an id of product |


> Response (200)

```json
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
}
```

> Response (404):
```json
{
  "error": "Product not found"
}
```

<!-- END_a285e63bc2d1a5b9428ae9aed745c779 -->

<!-- START_b7842ce7893c09eb3c53713f82c2e12d -->
### Update specific product

---
[**ROUTE**] `PUT api/products/{id}`

**Query parameters**

|Parameter|Type  |  Status   |      Description            |
|--------:|-----:|----------:|----------------------------:|
| id      | int  | required  | Represents an id of product |

**Body parameters**

|Parameter         | Type    | Status    |       Description                               |
|-----------------:|--------:|----------:|-------------------------------------------------|
| unit_id          | int     | required  | Represent an unit (kg,pc.)                      |
| vendor_id        | int     | required  | Represent a vendor (that delivers product)      |
| product_type_id  | int     | required  | Represents product type (physical, digital)     |
| name             | string  | required  | Represents product name                         |
| description      | string  | required  | Represents product description                  |
| categories       | array   | required  | Represents an array of category id's            |

> Response (204): [No content]

> Response (404): **(multiple scenarios)**
```json

  #1 {
   "error: "Unit not found"
  }

```
```json
  #2 {
    "error": "Brand not found"
  }
```
```json
#3 {
  "error": "Vendor not found"
}
```

```json
#4 {
  "error: "Product type not found"
}

```

> Response (409):
```json
  "error": "One of categories does not exist"
```

<!-- END_b7842ce7893c09eb3c53713f82c2e12d -->

<!-- START_1d809ca5e8b10fa7fdc75d04506a55ea -->
## Remove the specific product




[**ROUTE**] `DELETE api/products/{product}`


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