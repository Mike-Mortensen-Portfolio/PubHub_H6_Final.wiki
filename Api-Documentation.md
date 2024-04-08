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

### Authentication endpoint

| **API endpoint**     | **Description**                      | **Request Header**                           | **Request body**       | **Response body**              | **Status code**     |
|----------------------|--------------------------------------|----------------------------------------------|------------------------|--------------------------------|---------------------|
| `POST /auth/user`    | Registers a new user                 | None                                         | `UserCreateModel` item | `UserCreateResponseModel` item | Status 201 CREATED  |
| `POST /auth/token`   | Receives a token on successful login | string `email`, string `password`            | None                   | `TokenResponseModel` item      | Status 202 ACCEPTED |
| `POST /auth/refresh` | Refreshes an expired token           | string `expiredToken`, string `refreshToken` | None                   | `TokenResponseModel` item      | Status 202 ACCEPTED |
| `POST /auth/revoke`  | Removes the refresh token            | string `token`, string `refreshToken`        | None                   | None                           | Status 200 OK       |

### User endpoints

| **API endpoint**             | **Description**              | **Request Header**\* | **Request body**                       | **Response body**     | **Status code** |
|------------------------------|------------------------------|----------------------|----------------------------------------|-----------------------|-----------------|
| `GET /users/{id}`            | Gets a user                  |                      | guid `userId`                          | `UserInfoModel` item  | Status 200 OK   |
| `GET /users/{id}/books`      | Gets a users and their books |                      | guid `userId`                          | `BookInfoModel` array | Status 200 OK   |
| `PUT /users/{id}`            | Updates a user               |                      | guid `userId` & `UserUpdateModel` item | `UserInfoModel` item  | Status 200 OK   |
| `DELETE /users/{id}`         | Soft-deletes a user          |                      | guid `userId`                          | None                  | Status 200 OK   |
| `DELETE /users/{id}/suspend` | Suspends a user              |                      | guid `userId`                          | None                  | Status 200 OK   |

### Book endpoints

| **API endpoint**     | **Description**     | **Request Header**\* | **Request body**                       | **Response body**     | **Status code**    |
|----------------------|---------------------|----------------------|----------------------------------------|-----------------------|--------------------|
| `POST /books`        | Adds a book         |                      | `BookCreateModel` item                 | `BookInfoModel` item  | Status 201 CREATED |
| `GET /books`         | Gets all books      |                      | `BookQuery` item                       | `BookInfoModel` array | Status 200 OK      |
| `GET /books/{id}`    | Gets a book         |                      | guid `bookId`                          | `BookInfoModel` item  | Status 200 OK      |
| `PUT /books/{id}`    | Updates a book      |                      | guid `bookId` & `BookUpdateModel` item | `BookInfoModel` item  | Status 200 OK      |
| `DELETE /books/{id}` | Soft-deletes a book |                      | guid `bookId`                          | None                  | Status 200 OK      |

### Publisher endpoints

| **API endpoint**             | **Description**          | **Request Header**\* | **Request body**                                 | **Response body**          | **Status code**    |
|------------------------------|--------------------------|----------------------|--------------------------------------------------|----------------------------|--------------------|
| `POST /publishers`           | Adds a publisher         |                      | `PublisherCreateModel` item                      | `PublisherInfoModel` item  | Status 201 CREATED |
| `Get /publishers`            | Gets all publishers      |                      | `PublisherQuery` item                            | `PublisherInfoModel` array | Status 200 OK      |
| `GET /publishers/{id}`       | Gets a publisher         |                      | guid `publisherId`                               | `PublisherInfoModel` item  | Status 200 OK      |
| `GET /publishers/{id}/books` | Gets a publisher's books |                      | guid `publisherId`                               | `BookInfoModel` array      | Status 200 OK      |
| `PUT /publishers/{id}`       | Updates a publisher      |                      | guid `publisherId` & `PublisherUpdateModel` item | `PublisherInfoModel` item  | Status 200 OK      |
| `DELETE /publishers/{id}`    | Soft-deletes a publisher |                      | guid `publisherId`                               | None                       | Status 200 OK      |

### Author endpoint

| **API endpoint**       | **Description**       | **Request Header**\* | **Request body**         | **Response body**       | **Status code**                     |
|------------------------|-----------------------|----------------------|--------------------------|-------------------------|-------------------------------------|
| `POST /authors`        | Adds a author         |                      | `AuthorCreateModel` item | `AuthorInfoModel` item  | Status 201 CREATED or Status 200 OK |
| `GET /authors`         | Gets all author       |                      | None                     | `AuthorInfoModel` array | Status 200 OK                       |
| `GET /authors/{id}`    | Gets a author         |                      | guid `authorId`          | `AuthorInfoModel` item  | Status 200 OK                       |
| `DELETE /authors/{id}` | Soft-deletes a author |                      | guid `authorId`          | None                    | Status 200 OK                       |

### Genre endpoint

| **API endpoint**      | **Description**      | **Request Header**\* | **Request body**        | **Response body**      | **Status code**                     |
|-----------------------|----------------------|----------------------|-------------------------|------------------------|-------------------------------------|
| `POST /genres`        | Adds a genre         |                      | `GenreCreateModel` item | `GenreInfoModel` item  | Status 201 CREATED or Status 200 OK |
| `GET /genres`         | Gets all genres      |                      | None                    | `GenreInfoModel` array | Status 200 OK                       |
| `GET /genres/{id}`    | Gets a genre         |                      | guid `genreId`          | `GenreInfoModel` item  | Status 200 OK                       |
| `DELETE /genres/{id}` | Soft-deletes a genre |                      | guid `genreId`          | None                   | Status 200 OK                       |

### ContentType endpoint

| **API endpoint**    | **Description**       | **Request Header**\* | **Request body** | **Response body**            | **Status code** |
|---------------------|-----------------------|----------------------|------------------|------------------------------|-----------------|
| `GET /contentTypes` | Gets all contentTypes |                      | None             | `ContentTypeInfoModel` array | Status 200 OK   |

(*) - Whenever there is a this symbol in the **Request Header** it means that all the endpoints will have a string `Bearer` in their request headers.