# Categories

### Get all authenticated user's categorires
---

[**ROUTE**] `GET api/categories`

- There are some default categories you get

#### Query Parameters

Parameter | Type       |    Status   | Description
---------:|------------|------------:|---------------------------------------------------|
perPage   |  int       |   optional  | Total number of categories per page.              |
page      |  int       |   optional  | Get categories from page.                         |
name      |  string    |   optional  | Search categories by name.                        |

> Response (200):
```json
 {
  "data": [
    {
      "id": 1,
      "name": "Phones",
      "subcategory_id": null,
      "image": null
    },
    {
      "id": 2,
      "name": "Sport",
      "subcategory_id": null,
      "image": null
    },
    {
      "id": 3,
      "name": "Hardware",
      "subcategory_id": null,
      "image": null
    },
    {
      "id": 4,
      "name": "Software",
      "subcategory_id": null,
      "image": null
    },
    {
      "id": 5,
      "name": "Cars",
      "subcategory_id": null,
      "image": null
    }
  ],
  "total": 5,
  "currentPage": 1
}

```

<!-- END_109013899e0bc43247b0f00b67f889cf -->

<!-- START_2335abbed7f782ea7d7dd6df9c738d74 -->
## Add a new category.
---

[**ROUTE**] `POST api/accounts` 

**Body parameters**

Parameter           | Type       |    Status   | Description
--------------------|------------|------------:|---------------------------------------------------|
name                |  string    |   optional  | Represents name of category.                      |
subcategory_id      |  int       |   optional  | Get categories from page.                         |
image               |  string    |   optional  | Represents an image of category.                  |

> Response (201):

```json
{
    "message": "Successfully added new category"
}
```
> Response (500):

```json
{
    "error": "Server error, please try later."
}
```

### Update specific category
---
[**ROUTE**] `PUT api/categories/{id}`

**Query parameter**

Parameter           | Type       |    Status   | Description
--------------------|------------|------------:|---------------------------------------------------|
id                  |  int       |   required  | Represents an id of category.                     |

**Body Parameters**

Parameter           | Type       |    Status   | Description
--------------------|------------|------------:|---------------------------------------------------|
name                |  string    |   optional  | Represents name of category.                      |
subcategory_id      |  int       |   optional  | Get categories from page.                         |
image               |  string    |   optional  | Represents an image of category.                  |

> Response (204): [No content]

> Response (404):
```json
{
 "error": "Category not found" 
}
```

<!-- END_2335abbed7f782ea7d7dd6df9c738d74 -->

<!-- START_34925c1e31e7ecc53f8f52c8b1e91d44 -->
## Get the specific category details.

[**ROUTE**] `GET api/categories/{id}`

**Query parameter**

Parameter           | Type       |    Status   | Description
--------------------|------------|------------:|---------------------------------------------------|
id                  |  int       |   required  | Represents an id of category.                     |

> Example response (200):

```json
{
  "id": 2,
  "name": "Sport",
  "subcategory_id": null,
  "image": null
}
```
> Example response (404):

```json
{
    "error": "Category not found"
}
```

<!-- END_549109b98c9f25ebff47fb4dc23423b6 -->

<!-- START_7513823f87b59040507bd5ab26f9ceb5 -->
## Remove the specific category.
---

[**ROUTE**] `DELETE api/categories/{id}`

**Query parameter**

Parameter           | Type       |    Status   | Description
--------------------|------------|------------:|---------------------------------------------------|
id                  |  int       |   required  | Represents an id of category.                     |

> Response (204): [No content]

> Response (404):

```json
{
    "error": "Category not found"
}
```