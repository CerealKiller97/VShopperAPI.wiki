# Vendors

### Get all authenticated user's vendors
---
[**ROUTE**] `GET api/vendors`


<!-- END_f42e87598c8353944d88aa8de3b294a1 -->

<!-- START_1bde2ae91edc93f7bbabeaac8cf40f10 -->
### Add new vendor
---

[**ROUTE**] `POST api/vendors`

**Body parameters**

|Parameter| Type | Status | Description                                               |
|--------:|-----:|:-------:|:---------------------------------------------------------|
| name    |string|required|Represents vendor's name                                   |
| address |string|required|Represents vendor's address                                |
| pib     |int   |required|Represents vendor's Tax Identification Number [9 digits]   |
| phone   |string|required|Represents vendor's contact phone                          |
| email   |string|required|Represents vendor's email                                  |

> Response (201):
```json
  {
    "message": "Successfully added new vendor"
  }
```
> Response (500):

```json
  {
    "error": "Server error please try again"
  }
```
<!-- END_1bde2ae91edc93f7bbabeaac8cf40f10 -->

<!-- START_36f5888fe8bce09ddad954f2e83f3c7e -->
## Get specific vendor's details

> Example request:

### HTTP Request
`GET api/vendors/{vendor}`


<!-- END_36f5888fe8bce09ddad954f2e83f3c7e -->

<!-- START_926d9ec82336bf48eb63182a4f95ce9c -->
## Update the specified resource in storage.

> Example request:

### HTTP Request
`PUT api/vendors/{vendor}`

`PATCH api/vendors/{vendor}`


<!-- END_926d9ec82336bf48eb63182a4f95ce9c -->

<!-- START_705d08695c4e2d9e4ba3f3f548b7d82c -->
## Remove the specified resource from storage.

> Example request:


### HTTP Request
`DELETE api/vendors/{vendor}`


<!-- END_705d08695c4e2d9e4ba3f3f548b7d82c -->

<!-- START_760ddc8b4bee8ffc1fd3ebb7622b2f20 -->
## Display a listing of the resource.


> Example response (401):

```json
{
    "message": "Unauthenticated."
}
```
