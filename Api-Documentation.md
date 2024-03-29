## API Error response codes description

### Duplicate Problem Specification
We have this customized problem, which can be returned in the response body when a certain error occurs.

It will be thrown when an entity already persist in the backend storage with the same values that is being sent with the request. 

The Statuscode is 409 and you can read further about that specific status code by accessing this [link](https://www.webfx.com/web-development/glossary/http-status-codes/what-is-a-409-status-code/).

## API endpoints overview

### User endpoints

| **Api endpoint**            | **Description**              | **Request body**          | **Response body**  | **Status code**    |
|-----------------------------|------------------------------|---------------------------|--------------------|--------------------|
| `POST/users`                | Adds a user                  | UserCreateModel item      | None               | Status 201 CREATED |
| `GET/users/{id}`            | Gets a user                  | int                       | UserInfoModel item | Status 200 OK      |
| `GET/users/{id}/books`      | Gets a users and their books | int                       | BookInfoModel item | Status 200 OK      |
| `PUT/users/{id}`            | Updates a user               | int, UserUpdateModel item | UserInfoModel item | Status 200 OK      |
| `DELETE/users/{id}`         | Soft-deletes a user          | int                       | None               | Status 200 OK      |
| `DELETE/users/{id}/suspend` | Suspends a user              | int                       | None               | Status 200 OK      |

### Book endpoints

| **Api endpoint**    | **Description**     | **Request body**          | **Response body**      | **Status code**    |
|---------------------|---------------------|---------------------------|------------------------|--------------------|
| `POST/books`        | Adds a book         | BookCreateModel item      | None                   | Status 201 CREATED |
| `GET/books`         | Gets all books      | BookQuery item            | Array of BookInfoModel | Status 200 OK      |
| `GET/books/{id}`    | Gets a book         | int                       | BookInfoModel item     | Status 200 OK      |
| `PUT/books/{id}`    | Updates a book      | int, BookUpdateModel item | BookInfoModel item     | Status 200 OK      |
| `DELETE/books/{id}` | Soft-deletes a book | int                       | None                   | Status 200 OK      |

### Publisher endpoints

| **Api endpoint**            | **Description**          | **Request body**               | **Response body**                | **Status code**    |
|-----------------------------|--------------------------|--------------------------------|----------------------------------|--------------------|
| `POST/publishers`           | Adds a publisher         | PublisherCreateModel item      | None                             | Status 201 CREATED |
| `Get/publishers`            | Gets all publishers      | None                           | Array of PublisherInfoModel item | Status 200 OK      |
| `GET/publishers/{id}`       | Gets a publisher         | int                            | PublisherInfoModel item          | Status 200 OK      |
| `GET/publishers/{id}/books` | Gets a publisher's books | int                            | Array of BookInfoModel item      | Status 200 OK      |
| `PUT/publishers/{id}`       | Updates a publisher      | int, PublisherUpdateModel item | None                             | Status 200 OK      |
| `DELETE/publishers/{id}`    | Soft-deletes a publisher | int                            | None                             | Status 200 OK      |