This will include the API endpoints in further details, in case the overview tables didn't provide sufficient information.

## Authentication endpoints

#### `POST /auth/user`

**Request body example:**
```json 
{
  "name": "string",
  "surname": "string",
  "birthday": "2024-04-08",
  "account": {
    "email": "string",
    "password": "string"
  }
}
```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 201 CREATED </td>
<td>

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "email": "string",
  "name": "string",
  "surname": "string",
  "birthday": "2024-04-08",
  "accountType": "string"
}
```

</td>
</tr>
<tr>
<td> 
400 BAD REQUEST
<p>500 SERVER ERROR</p>
422 CLIENT ERROR
</td>
<td>

```json
{
  "type": "string",
  "title": "string",
  "status": 0,
  "detail": "string",
  "instance": "string",
  "additionalProp1": "string",
  "additionalProp2": "string",
  "additionalProp3": "string"
}
```

</td>
</tr>
</table>   

#### `POST /auth/token`

**Request Header example:**
```c#
string email = "",
string password = ""
```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 202 ACCEPTED</td>
<td>

```json
{
  "token": "string",
  "refreshToken": "string"
}
```

</td>
</tr>
<tr>
<td> 
400 BAD REQUEST
<p>500 SERVER ERROR</p>

</td>
<td>

```json
{
  "type": "string",
  "title": "string",
  "status": 0,
  "detail": "string",
  "instance": "string",
  "additionalProp1": "string",
  "additionalProp2": "string",
  "additionalProp3": "string"
}
```

</td>
</tr>
</table> 

#### `POST /auth/refresh`

#### `POST /auth/revoke`

## User endpoint

#### `GET /users/{id}`

#### `GET /users/{id}/books`

#### `PUT /users/{id}`

#### `DELETE /users/{id}`

#### `DELETE /users/{id}/suspend`

## Book endpoints

#### `POST /books`

#### `GET /books`

#### `GET /books/{id}`

#### `PUT /books/{id}`

#### `DELETE /books/{id}`

## Publisher endpoints

#### `POST /publishers`

#### `Get /publishers`

#### `GET /publishers/{id}`

#### `GET /publishers/{id}/books`

#### `PUT /publishers/{id}`

#### `DELETE /publishers/{id}`

## Author endpoints

#### `POST /authors`

#### `GET /authors`

#### `GET /authors/{id}`

#### `DELETE /authors/{id}`

## Genre endpoints

#### `POST /genres`

#### `GET /genres`

#### `GET /genres/{id}`

#### `DELETE /genres/{id}`

## ContentType endpoints

#### `GET /contentTypes`