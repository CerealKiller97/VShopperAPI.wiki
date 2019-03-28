# Accounts

<!-- START_2aec2942df5caa3ceb291b37cb3f8441 -->
## Get authenticated user&#039;s info
---

[**ROUTE**] `GET api/accounts`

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
---
[**ROUTE**] `POST api/accounts`

#### Body Parameters 
- **Content-Type** must be multipart/form-data!

Parameter              | Type    | Status     | Description                                |
---------------------- | ------- | ---------  | ------------------------------------------ |
 name                  | string  |  required  | Represents name of a account               |
 email                 | string  |  required  | Represents email of a account              |
 password              | string  |  required  | Represents password of a account           |
 password_confirmation | string  |  required  | Represents confirmed password of a account |
 address               | string  |  required  | Represents address of a account            |
 image                 | image   |  required  | Represents an image id of a account        |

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
---

[**ROUTE**] `api/account/{id}`

**Query parameters**

|Parameter| Type | Status    | Description              | 
|--------:|-----:| ---------:| ------------------------:| 
|    id   |  int |  required | The id of the account    |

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

<!-- END_9b44b4cf3baf08caef7a0b0feb798b91 -->

<!-- START_09355645fc0ffe74ed6131e59d16b75b -->
## Update the authenticated user&#039;s account
---
[ROUTE] `PUT api/accounts`

**Body parameters**

Parameter              | Type    | Status     | Description                                |
---------------------- | ------- | ---------  | ------------------------------------------ |
 name                  | string  |  required  | Represents name of a account               |
 address               | string  |  required  | Represents address of a account            |
 image                 | image   |  required  | Represents an image id of a account        |

> Response (204) [No Content]


>  Response (500):

```json
{
    "error": "Server error, plase try again"
}
```

### Update authenticated user's password
---
[ROUTE] `PATCH api/accounts`

 **Body Parameters**

Parameter              | Type     | Status     | Description
---------------------- | -------  | ---------- | ------------------------------------------ |
 password              | string   |  required  | Represents password of a account           |
 password_confirmation | string   |  required  | Represents confirmed password of a account |

>

<!-- END_09355645fc0ffe74ed6131e59d16b75b -->

<!-- START_63ade56ead934b427331840fb76fdbae -->
## Deactivate authenticated user&#039;s account
---

[ROUTE] `api/accounts`

> Response (204): [No content]


> Response (500):

```json
{
    "error": "Server error, plase try again"
}
```