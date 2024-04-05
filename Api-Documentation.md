## API Error response codes description

### Duplicate Problem Specification
If you recieved this repsonse it means that the attempt to persist an entity yielded a conflict - this specific conflict represents a duplication error and essentially means that the entity already exists.

Make sure to only push data for creation that is not already persisted. If you intended to update an entity use the update endpoints for the respective endpoint you're attempting to update.

The Statuscode is 409 and you can read further about that specific status code by accessing this [link](https://www.webfx.com/web-development/glossary/http-status-codes/what-is-a-409-status-code/).

### Validation Problem Specification
If you received this response it means that one or more properties in the request were invalid - this could represent that one or more values weren't in the request or simply not equals to the needed body.

Make sure that you're pushing the right data in when you're requesting or sending data.

The Statuscode is 400 and you can read further about that specific status code by accessing this [link](https://www.webfx.com/web-development/glossary/http-status-codes/what-is-a-400-status-code/).

## API endpoints overview

### User endpoints

| **API endpoint**             | **Description**              | **Request body**          | **Response body**    | **Status code**    |
|------------------------------|------------------------------|---------------------------|----------------------|--------------------|
| `POST /users`                | Adds a user                  | `UserCreateModel` item    | None                 | Status 201 CREATED |
| `GET /users/{id}`            | Gets a user                  | None                      | `UserInfoModel` item | Status 200 OK      |
| `GET /users/{id}/books`      | Gets a users and their books | None                      | `BookInfoModel` item | Status 200 OK      |
| `PUT /users/{id}`            | Updates a user               | `UserUpdateModel` item    | `UserInfoModel` item | Status 200 OK      |
| `DELETE /users/{id}`         | Soft-deletes a user          | None                      | None                 | Status 200 OK      |
| `DELETE /users/{id}/suspend` | Suspends a user              | None                      | None                 | Status 200 OK      |

### Book endpoints

| **API endpoint**     | **Description**     | **Request body**          | **Response body**      | **Status code**    |
|----------------------|---------------------|---------------------------|------------------------|--------------------|
| `POST /books`        | Adds a book         | `BookCreateModel` item    | None                   | Status 201 CREATED |
| `GET /books`         | Gets all books      | `BookQuery` item          | `BookInfoModel` array  | Status 200 OK      |
| `GET /books/{id}`    | Gets a book         | None                      | `BookInfoModel` item   | Status 200 OK      |
| `PUT /books/{id}`    | Updates a book      | `BookUpdateModel` item    | `BookInfoModel` item   | Status 200 OK      |
| `DELETE /books/{id}` | Soft-deletes a book | None                      | None                   | Status 200 OK      |

### Publisher endpoints

| **API endpoint**             | **Description**          | **Request body**               | **Response body**                | **Status code**    |
|------------------------------|--------------------------|--------------------------------|----------------------------------|--------------------|
| `POST /publishers`           | Adds a publisher         | `PublisherCreateModel` item    | None                             | Status 201 CREATED |
| `Get /publishers`            | Gets all publishers      | None                           | `PublisherInfoModel` array       | Status 200 OK      |
| `GET /publishers/{id}`       | Gets a publisher         | None                           | `PublisherInfoModel` item        | Status 200 OK      |
| `GET /publishers/{id}/books` | Gets a publisher's books | None                           | `BookInfoModel` item             | Status 200 OK      |
| `PUT /publishers/{id}`       | Updates a publisher      | `PublisherUpdateModel` item    | None                             | Status 200 OK      |
| `DELETE /publishers/{id}`    | Soft-deletes a publisher | None                           | None                             | Status 200 OK      |