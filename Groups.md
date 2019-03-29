# Groups

### Get all autenticated user groups
---
[**ROUTE**] `GET api/groups`

- There are some default groups you get

**Query Parameters**

Parameter | Type       |    Status   | Description
---------:|------------|------------:|---------------------------------------------------|
perPage   |  int       |   optional  | Total number of groups per page.                  |
page      |  int       |   optional  | Get groups from page.                             |
name      |  string    |   optional  | Search group by name.                             |



<!-- END_007018a8a9f15c2d47fcb105431ffeee -->

<!-- START_15c22564ad248f952405021410fd1d25 -->
## Add new group.
---
[**ROUTE**] `POST api/groups`

**Body Parameters**

Parameter | Type       |    Status   | Description
---------:|------------|------------:|---------------------------------------------------|
name      |  string    |   required  | Represents group name.                            |


<!-- END_15c22564ad248f952405021410fd1d25 -->

<!-- START_a209a43173c7c4aaf7ab070d77fb7f0c -->
## Get the specific group.
---
[**ROUTE**] `GET api/groups/{id}`

**Query Parameters**

Parameter | Type       |    Status   | Description
---------:|------------|------------:|---------------------------------------------------|
id        |  int       |   required  | Represents group id.                              |


> Response (200):
```json
   {
      "id": 1,
      "name": "Subscribers"
   }
```

> Response (404):
```json
  "error": "Group not found"
```

<!-- END_a209a43173c7c4aaf7ab070d77fb7f0c -->

<!-- START_5b84408c838201930093112a7621935c -->
## Update the specific group.
---

[**ROUTE**] `PUT api/groups/{id}`

**Query Parameters**

Parameter | Type       |    Status   | Description
---------:|------------|------------:|---------------------------------------------------|
id        |  int       |   required  | Represents group id.                              |


> Response (204) [No content]

> Response (404):
```json
  "error": "Group not found"
```

<!-- END_5b84408c838201930093112a7621935c -->

<!-- START_bd4f731f3f84c755053406b8971eba1f -->
## Remove the specific group.
---

[**ROUTE**] `DELETE api/groups/{id}`

**Query Parameters**

Parameter | Type       |    Status   | Description
---------:|------------|------------:|---------------------------------------------------|
id        |  int       |   required  | Represents group id.                              |

> Response (204) [No content]

> Response (404):
```json
  "error": "Group not found"
```