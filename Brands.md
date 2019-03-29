# Brands

### Get all brands from authenticated user
---
[**ROUTE**] `GET api/brands`

#### Body Parameters

|Parameter | Type    | Status     |  Description                                                  |
|--------- | ------- | -----------| --------------------------------------------------------------|
| name     | string  |  optional  |  Search brand by name                                         |
| perPage  | integer |  optional  |  Total number of brands per page.                             |
| page     | integer |  optional  |  Parameter page represents that page you want to see brands.  | 

> Response (200): 
```json
{
  "data": [
    {
      "id": 6,
      "name": "Thrust"
    }
  ],
  "total": 1,
  "currentPage": 1
}
```
<!-- END_49314ee162f7e839596684af0fed40e9 -->

<!-- START_745f1520c22769b1767899facf665d2b -->
## Add a new brand.
--- 
[**ROUTE**] `POST api/brands`

**Body Parameters**

|Parameter | Type    | Status     |  Description                                                  |
|--------- | ------- | -----------| --------------------------------------------------------------|
| name     | string  |  required  | Represents brand name                                         |

> Response (201):

```json
{
    "message": "Successfully added new brand."
}
```
> Response (500):

```json
{
    "error": "Server error please try again."
}
```

### HTTP Request
---
[**ROUTE**] `GET api/brands/{id}`

**Query Parameters**

Parameter | Status     | Description
----------|------------|--------------------
    id    |  required  | The id of the brand

> Response (200):

```json
{
    "id": 1,
    "name": "Brand name"
}
```
> Response (404):

```json
{
    "error": "Brand not found"
}
```
<!-- END_d6817829cfe616a73d4ac4da93453508 -->

<!-- START_042c9bfce86a99d5c778f8e02c29a5d7 -->
## Update a specific brand.
---
[**ROUTE**] `PUT api/brands/{id}`

**Query Parameters**

|Parameter | Status     | Description         |
|----------|------------|-------------------- |
|    id    |  required  | The id of the brand |

**Body parameters**

|Parameter | Status     | Description           |
|----------|------------|--------------------   |
|    name  | required   | Represents brand name |

> Response (204): [No content]

> Response (404):

```json
{
    "error": "Brand not found"
}
```
> Response (500):

```json
{
    "error": "Server error please try again."
}
```
<!-- END_042c9bfce86a99d5c778f8e02c29a5d7 -->

<!-- START_6bc624c1de327f8a14d11df082f18630 -->
## Delete a specific brand.
---
[**ROUTE**] `DELETE api/brands/{id}`

**Query Parameters**

|Parameter | Status     | Description         |
|----------|------------|-------------------- |
|    id    |  required  | The id of the brand |

**Body parameters**

|Parameter | Status     | Description           |
|----------|------------|--------------------   |
|    name  | required   | Represents brand name |

> Response (204): [No content]

> Response (404):

```json
{
    "error": "Brand not found"
}
```
> Response (500):

```json
{
    "error": "Server error please try again."
}
```