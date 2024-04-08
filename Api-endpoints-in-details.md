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
string email = "emailAddressHere";
string password = "passwordHere";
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
<p>401 UNAUTHORIZED</p>
500 SERVER ERROR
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

**Request Header example:**

```c#
string expiredToken= "expiredTokenHere";
string refreshToken= "refreshTokenHere";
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
  "token": "expiredToken",
  "refreshToken": "refreshToken"
}
```

</td>
</tr>
<tr>
<td> 
400 BAD REQUEST
<p>404 NOT FOUND</p>
500 SERVER ERROR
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

#### `POST /auth/revoke`

**Request Header example:**

```c#
string expiredToken= "expiredTokenHere";
string refreshToken= "refreshTokenHere";
```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

```No Response body```

</td>
</tr>
<tr>
<td> 
400 BAD REQUEST
<p>404 NOT FOUND</p>
500 SERVER ERROR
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

## User endpoint

#### `GET /users/{id}`

**Request body example:**

```c#
Guid userId = "userIdGuidHere";
```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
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
404 NOT FOUND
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

#### `GET /users/{id}/books`

**Request body example:**

```c#
Guid userId = "userIdGuidHere";
```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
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
404 NOT FOUND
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

#### `PUT /users/{id}`

**Request body example:**

```c#
Guid userId = "userIdGuidHere";
```

```json
{
  "name": "string",
  "surname": "string",
  "birthday": "2024-04-08",
  "account": {
    "email": "string"
  }
}
```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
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
404 NOT FOUND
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

#### `DELETE /users/{id}`

**Request body example:**

```c#
Guid userId = "userIdGuidHere";
```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

```No Response Body```

</td>
</tr>
<tr>
<td> 
404 NOT FOUND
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

#### `DELETE /users/{id}/suspend`

**Request body example:**

```c#
Guid userId = "userIdGuidHere";
```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

```No Response Body```

</td>
</tr>
<tr>
<td> 500 SERVER ERROR </td>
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

## Book endpoints

#### `POST /books`

**Request body example:**

```json
{
  "contentTypeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "publisherId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "title": "string",
  "coverImage": "string",
  "bookContent": "string",
  "publicationDate": "2024-04-08",
  "length": 0,
  "isHidden": true,
  "authorIds": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ],
  "genreIds": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ]
}
```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 201 CREATED</td>
<td>

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "publisher": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "name": "string"
  },
  "title": "string",
  "coverImage": "string",
  "contentType": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "name": "string"
  },
  "publicationDate": "2024-04-08",
  "length": 0,
  "genres": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "name": "string"
    }
  ],
  "authors": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "name": "string"
    }
  ]
}
```

</td>
</tr>
<tr>
<td> 
409 CONFLICT
<p>422 CLIENT ERROR</p>
500 SERVER ERROR 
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

#### `GET /books`

**Request body example:**

```c#
Book Query = new BookQuery(){
   OrderBy = OrderBy.PublicationDate,
   Genres = new Genre[string1, string2],
   Descending = true,
   Max = 10,
   Page = 1,
   SearchKey = string.Empty
};
```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

```json
[
  {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "publisher": {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "name": "string"
    },
    "title": "string",
    "coverImage": "string",
    "contentType": {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "name": "string"
    },
    "publicationDate": "2024-04-08",
    "length": 0,
    "genres": [
      {
        "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        "name": "string"
      }
    ],
    "authors": [
      {
        "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        "name": "string"
      }
    ]
  }
]
```

</td>
</tr>
<tr>
<td> 500 SERVER ERROR </td>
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

#### `GET /books/{id}`

**Request body example:**

```c#
Guid bookId = "bookIdHere";
```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "publisher": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "name": "string"
  },
  "title": "string",
  "coverImage": "string",
  "contentType": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "name": "string"
  },
  "publicationDate": "2024-04-08",
  "length": 0,
  "genres": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "name": "string"
    }
  ],
  "authors": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "name": "string"
    }
  ]
}
```

</td>
</tr>
<tr>
<td> 404 NOT FOUND<p>500 SERVER ERROR</p> </td>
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

#### `PUT /books/{id}`

**Request body example:**

```c#
Guid bookId = "bookIdHere";
```

```json
{
  "contentTypeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "publisherId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "title": "string",
  "coverImage": "string",
  "bookContent": "string",
  "publicationDate": "2024-04-08",
  "length": 0,
  "isHidden": true,
  "authorIds": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ],
  "genreIds": [
    "3fa85f64-5717-4562-b3fc-2c963f66afa6"
  ]
}
```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "publisher": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "name": "string"
  },
  "title": "string",
  "coverImage": "string",
  "contentType": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "name": "string"
  },
  "publicationDate": "2024-04-08",
  "length": 0,
  "genres": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "name": "string"
    }
  ],
  "authors": [
    {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "name": "string"
    }
  ]
}
```

</td>
</tr>
<tr>
<td> 404 NOT FOUND<p>422 CLIENT ERROR</p><p>500 SERVER ERROR</p> </td>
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

#### `DELETE /books/{id}`

**Request body example:**

```c#
Guid bookId = "bookIdHere";
```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

```No response body```

</td>
</tr>
<tr>
<td> 500 SERVER ERROR </td>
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

## Publisher endpoints

#### `POST /publishers`

**Request body example:**

```json
{
  "name": "string",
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
<td> 201 CREATED</td>
<td>

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "email": "string",
  "name": "string"
}
```

</td>
</tr>
<tr>
<td> 400 BAD REQUEST<p>500 SERVER ERROR</p> </td>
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

#### `Get /publishers`

**Request body example:**

```c#
PublisherQuery = new PublisherQuery(){
   OrderBy = OrderBy.Name,
   Descending = true,
   Max = 10,
   Page = 1,
   SearchKey = string.Empty
};
```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

```json
[
  {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "email": "string",
    "name": "string"
  }
]
```

</td>
</tr>
<tr>
<td> 500 SERVER ERROR </td>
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

#### `GET /publishers/{id}`

**Request body example:**

```c#
Guid publisherId = "publisherIdHere";
```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "email": "string",
  "name": "string"
}
```

</td>
</tr>
<tr>
<td> 404 NOT FOUND<p>500 SERVER ERROR</p> </td>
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

#### `GET /publishers/{id}/books`

**Request body example:**

```c#
Guid publisherId = "publisherIdHere";
```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

```json
[
  {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "publisher": {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "name": "string"
    },
    "title": "string",
    "coverImage": "string",
    "contentType": {
      "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
      "name": "string"
    },
    "publicationDate": "2024-04-08",
    "length": 0,
    "genres": [
      {
        "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        "name": "string"
      }
    ],
    "authors": [
      {
        "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
        "name": "string"
      }
    ]
  }
]
```

</td>
</tr>
<tr>
<td> 404 NOT FOUND<p>500 SERVER ERROR</p> </td>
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

#### `PUT /publishers/{id}`

**Request body example:**

```c#
Guid publisherId = "publisherIdHere";
```

```json
{
  "name": "string",
  "account": {
    "email": "string"
  }
}
```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "email": "string",
  "name": "string"
}
```

</td>
</tr>
<tr>
<td> 404 NOT FOUND<p>500 SERVER ERROR</p> </td>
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

#### `DELETE /publishers/{id}`

**Request body example:**

```c#
Guid publisherId = "publisherIdHere";
```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

```No response body```

</td>
</tr>
<tr>
<td> 404 NOT FOUND<p>500 SERVER ERROR</p> </td>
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

## Author endpoints

#### `POST /authors`

**Request body example:**

```json
{
  "name": "string"
}
```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS<p>201 CREATED</p></td>
<td>

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "string"
}
```

</td>
</tr>
<tr>
<td> 500 SERVER ERROR </td>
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

#### `GET /authors`

**Request body example:**

```No Request body```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

```json
[
  {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "name": "string"
  }
]
```

</td>
</tr>
<tr>
<td> 500 SERVER ERROR </td>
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

#### `GET /authors/{id}`

**Request body example:**

```c#
Guid authorId = "authorIdHere";
```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

```json
  {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "name": "string"
  }
```

</td>
</tr>
<tr>
<td> 404 NOT FOUND<p>500 SERVER ERROR</p> </td>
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

#### `DELETE /authors/{id}`

**Request body example:**

```c#
Guid authorId = "authorIdHere";
```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

```No response body```

</td>
</tr>
<tr>
<td> 404 NOT FOUND<p>500 SERVER ERROR</p> </td>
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

## Genre endpoints

#### `POST /genres`

**Request body example:**

```json
{
  "name": "string"
}
```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS<p>201 CREATED</p></td>
<td>

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "string"
}
```

</td>
</tr>
<tr>
<td> 500 SERVER ERROR </td>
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

#### `GET /genres`

**Request body example:**

```No request body```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

```json
[
  {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "name": "string"
  }
]
```

</td>
</tr>
<tr>
<td> 500 SERVER ERROR </td>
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

#### `GET /genres/{id}`

**Request body example:**

```c#
Guid genreId = "genreIdHere";
```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

```json
{
  "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "name": "string"
}
```

</td>
</tr>
<tr>
<td> 404 NOT FOUND<p>500 SERVER ERROR</p> </td>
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

#### `DELETE /genres/{id}`

**Request body example:**

```c#
Guid genreId = "genreIdHere";
```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

```No response body```

</td>
</tr>
<tr>
<td> 404 NOT FOUND<p>500 SERVER ERROR</p> </td>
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

## ContentType endpoints

#### `GET /contentTypes`

**Request body example:**

```No request body```

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

```json
[
  {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "name": "string"
  }
]
```

</td>
</tr>
<tr>
<td> 500 SERVER ERROR </td>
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