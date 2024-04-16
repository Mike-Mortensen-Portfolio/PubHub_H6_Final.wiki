This will include the API endpoints in further details, in case the overview tables didn't provide sufficient information. All of the endpoints, except the Authentication endpoints, will also be authenticated on the request they make, in order to secure the API.

## Authentication endpoints

#### `POST /auth/user`

This endpoint is to register an end-user of the Book mobile or Book web applications, there need to be provided a certain information of the new user when registering them in the system. In return the information of that user and a set of tokens will be given to authenticate the user in the application. 

**Request body example:**

`UserCreateModel` with following data values:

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

`UserCreatedResponseModel` with following data values:
```json
{
  "userInfo": {
    "id": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
    "email": "string",
    "name": "string",
    "surname": "string",
    "birthday": "2024-04-08",
    "accountType": "string"
  },
  "tokenResponseModel": {
    "token": "string",
    "refreshToken": "string"
  }
}
```

</td>
</tr>
<tr>
<td> 
400 BAD REQUEST
<p>500 SERVER ERROR</p>
422 UNPROCESSABLE CONTENT
</td>
<td>

`Results.Problem` will get returned with some of the following data values:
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

This is normally the endpoint which will be reached when an account is attempting to login to either of the applications. In return they'll retrieve a `token` and a `refresh token`.

**Request Header example:**

`email`: The email of the account trying to retrieve a token.

`password`: The password of the account trying to retrieve a token.

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 202 ACCEPTED</td>
<td>

`TokenResponseModel` with following data values:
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

`Results.Problem` will get returned with some of the following data values:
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

This endpoint is for when a `token` expires in the application. It is expected that there will be sent the `expired token` along with the `refresh token` in the request header and in return a new set of `token` and `refresh token` will be given.

**Request Header example:**

`expiredToken`: The expired token of the accessing account.

`refreshToken`: The refresh token of the accessing account.

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 202 ACCEPTED</td>
<td>

`TokenResponseModel` with following data values:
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

`Results.Problem` will get returned with some of the following data values:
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

This endpoint will be reached when the `refresh token` needs to be removed from an account. The `token` and `refresh token` will have to be provided in the Request headers as shown below.

**Request Header example:**

`token`: The token of the accessing account.

`refreshToken`: The refresh token of the accessing account.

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

`Results.Problem` will get returned with some of the following data values:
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

## User endpoints

#### `GET /users/{id}`

This endpoint will be reached if there's a request to get information about a single user. There need to be provided with the user's identifier, and only that user can access that information. If the person has the right access, they will in return get that information.

**URL parameters:**

`Id`: The identifier of the user.

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

`UserInfoModel` with following data values:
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

`Results.Problem` will get returned with some of the following data values:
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

This endpoint will be reached by a specific end-user trying to retrieve all the books that they either own or have a subscription to.

**Request body example:**

`Id`: The identifier of the user.

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

`List<BookInfoModel>` with following data values:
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
<td> 
404 NOT FOUND
<p>500 SERVER ERROR</p>
</td>
<td>

`Results.Problem` will get returned with some of the following data values:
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

#### `GET /users/{id}/books/{bookId}`

Used by users to retrieve content of books they have been granted access to.

**URL parameters:**

`id`: The identifier of the user.

`bookId`: The identifier of the book. The user must have access to this book.

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

`UserBookContentModel` with following data values:
```json
{
  "bookContent": "string",
  "accessTypeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "progressInProcent": 0,
  "acquireDate": "2024-04-16T08:51:01.957Z"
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

`Results.Problem` will get returned with some of the following data values:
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

This endpoint will be reached when a user tries to update their personal information, and there will also be made checks on the user being who they actually say that they are.

**Request body example:**

`Id`: The identifier of the user.

`UserUpdateModel` with following data values:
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

`UserInfoModel` with following data values:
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

`Results.Problem` will get returned with some of the following data values:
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

#### `PUT /users/{id}/books`

Update the progress data for a given book in a users library. The progress is in percent and will be calculated on the client, so that it can resume the content from were the user left of.

**URL parameters:**

`id`: The identifier of the user.

**Request body example:**

`UserBookUpdateModel` with following data values:
```json
{
  "bookId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "progressInProcent": 0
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

`UserBookInfoModel` with following data values:
```json
{
  "userBookId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "bookId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "userId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "accessTypeId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "progressInProcent": 0,
  "acquireDate": "2024-04-16T09:13:10.165Z"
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

`Results.Problem` will get returned with some of the following data values:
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

When a user wants to delete themselves, we will soft-delete them in the database and remove their account from our database.

**Request body example:**

`Id`: The identifier of the user.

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

`Results.Problem` will get returned with some of the following data values:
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

This endpoint is reached when suspending a user, so they will get the account type of suspsended instead of having the user account type.

**Request body example:**

`Id`: The identifier of the user.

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

`Results.Problem` will get returned with some of the following data values:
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

This endpoint is reached when a publisher is adding a new audio- or e-book to the database.

**Request body example:**

`BookCreateModel` with following data values:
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

`BookInfoModel` with following data values:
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
<p>422 UNPROCESSABLE CONTENT</p>
500 SERVER ERROR 
</td>
<td>

`Results.Problem` will get returned with some of the following data values:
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

This endpoint is retrieved when needing a list of all books in a database, where they is expected to be passed in a query so sort the books in the wished way for the user.

**Request body example:**

`OrderBy`: What you want to order by on the list of books.

`Genres`: What types of genres you want the books to have.

`Descending`: Whether the list should be descending or not.

`Max`: How many books you want shown per page.

`Page`: What page you want to start on.

`SearchKey`: A string to specify something on a book to narrow in the search.

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

`List<BookInfoModel>` with following data values:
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

`Results.Problem` will get returned with some of the following data values:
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

The endpoint will be reached if there's a wanting information about a specific book; here there will be checked whether the user has some sort of owner privilege to even obtain these information.

**Request body example:**

`Id`: The identifier of the book.

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

`BookInfoModel` with following data values:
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

`Results.Problem` will get returned with some of the following data values:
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

Will be reached if a publisher wishes to update some information on one of the books that they own. This endpoint, however, isn't currently in a working state and in the prototype the publisher cannot update a book at the current state.

**Request body example:**

`Id`: The identifier of the book.

`BookUpdateModel` with following data values:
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

`BookInfoModel` with following data values:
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
<td> 404 NOT FOUND<p>422 UNPROCESSABLE CONTENT</p><p>500 SERVER ERROR</p> </td>
<td>

`Results.Problem` will get returned with some of the following data values:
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

This endpoint will be reached if a publisher wishes to remove their book from the database, so that it isn't accessible any longer to any consumers.

**Request body example:**

`Id`: The identifier of the book.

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

`Results.Problem` will get returned with some of the following data values:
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

This endpoint will be reached when an operator will be adding new publishers to the system and only *they* can add publishers. 

**Request body example:**

`PublisherCreateModel` with following data values:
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

`PublisherInfoModel` with following data values:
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

`Results.Problem` will get returned with some of the following data values:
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

This endpoint is used to retrieve all existing publishers already in-cooperated in our system. 

**Request body example:**

`OrderBy`: What you want to order by on the list of publishers.

`Descending`: Whether the list should be descending or not.

`Max`: How many publishers you want shown per page.

`Page`: What page you want to start on.

`SearchKey`: A string to specify something on a publisher to narrow in the search.

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

`List<PublisherInfoModel>` with following data values:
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

`Results.Problem` will get returned with some of the following data values:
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

This endpoint will return one specific publisher by the given identifier, and it is only that specific publisher or operator that should be able to get this kind of information.

**Request body example:**

`Id`: The identifier of the publisher.

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

`PublisherInfoModel` with following data values:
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

`Results.Problem` will get returned with some of the following data values:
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

This endpoint will be reached when a publisher wants a list of all their owned books. Here there is a check on whether the publisher really is the publishers of the books in the list.

**Request body example:**

`Id`: The identifier of the publisher

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

`List<BookInfoModel>` with following data values:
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

`Results.Problem` will get returned with some of the following data values:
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

ARSTARST
#### `GET /publishers/{id}/books/{bookId}`
Used by publishers to retreive content of their books.

**URL parameters:**

`id`: The identifier of the publisher.

`bookId`: The identifier of the book. The book must be associated with the publisher.

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

`UserBookContentModel` with following data values:
```json
{
  "bookContent": "string"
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

`Results.Problem` will get returned with some of the following data values:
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

This endpoint will be reached in case a publisher needs to update their name or account in any ways. Again, with a check that the publisher who is attempting to access this endpoint, is the actual publisher which account will be updated.

**Request body example:**

`Id`: The identifier of the publisher.

`PublisherUpdateModel` with following data values:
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

`PublisherInfoModel` with following data values:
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

`Results.Problem` will get returned with some of the following data values:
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

This endpoint will be reached when a publisher wishes to leave and be removed from the system.

**Request body example:**

`Id`: The identifier of the publisher.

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

`Results.Problem` will get returned with some of the following data values:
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

This endpoint will be reached when there is a new author being added to a book; only publishers will be able to add them.

**Request body example:**

`AuthorCreateModel` with following data values:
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

`AuthorInfoModel` with following data values:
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

`Results.Problem` will get returned with some of the following data values:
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

This endpoint will retrieve a list of all authors already existing in the database.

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

`List<AuthorInfoModel>` with following data values:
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

`Results.Problem` will get returned with some of the following data values:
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

This endpoint will be reached whenever information is needed about a specific author.

**Request body example:**

`Id`: The identifier for the author.

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

`AuthorInfoModel` with following data values:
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

`Results.Problem` will get returned with some of the following data values:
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

This endpoint will be reached when an author needs to be removed from the database.

**Request body example:**

`Id`: The identifier of the author.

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

`Results.Problem` will get returned with some of the following data values:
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

This endpoint will be reached when there's a new genre being added to the database.

**Request body example:**

`GenreCreateModel` with following data values:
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

`GenreInfoModel` with following data values:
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

`Results.Problem` will get returned with some of the following data values:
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

This endpoint will be reached when you want to retrieve all genres in the form of a list.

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

`List<GenreInfoModel>` with following data values:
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

`Results.Problem` will get returned with some of the following data values:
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

This endpoint will be reached when you want to get information about a single specific genre.

**Request body example:**

`Id`: The identifier of the genre.

**Response body examples:**

<table>
<tr>
<td> Status codes </td> <td> Response bodies </td>
</tr>
<tr>
<td> 200 SUCCESS</td>
<td>

`GenreInfoModel` with following data values:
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

`Results.Problem` will get returned with some of the following data values:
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

This endpoint will be reached when a specific genre needs to be removed from the system.

**Request body example:**

`Id`: The identifier of the genre.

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

`Results.Problem` will get returned with some of the following data values:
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

This endpoint will be reached when you want to retrieve a list of all existing content types.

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

`List<ContentTypeInfoModel>` with following data values:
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

`Results.Problem` will get returned with some of the following data values:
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