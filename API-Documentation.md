## API Error response codes description

### Duplicate Problem Specification
If you recieved this repsonse it means that the attempt to persist an entity yielded a conflict - this specific conflict represents a duplication error and essentially means that the entity already exists.

Make sure to only push data for creation that is not already persisted. If you intended to update an entity use the update endpoints for the respective endpoint you're attempting to update.

The Statuscode is 409 and you can read further about that specific status code by accessing this [link](https://datatracker.ietf.org/doc/html/rfc9110#name-409-conflict).

### Validation Problem Specification
If you received this response it means that one or more properties in the request were invalid - this could represent that one or more values weren't in the request or simply not equals to the needed body.

Make sure that you're pushing the right data in when you're requesting or sending data.

The Statuscode is 400 and you can read further about that specific status code by accessing this [link](https://datatracker.ietf.org/doc/html/rfc9110#name-400-bad-request).

## API endpoints overview

### Authentication endpoint

| **API endpoint**     | **Description**                      | **Request Header**                           | **Request body**       | **Response body**              | **Status code**     |
|----------------------|--------------------------------------|----------------------------------------------|------------------------|--------------------------------|---------------------|
| [`POST /auth/user`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#post-authuser)    | Registers a new user                 | None                                         | `UserCreateModel` item | `UserCreateResponseModel` item | Status 201 CREATED  |
| [`POST /auth/token`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#post-authtoken)   | Receives a token on successful login | string `email`, string `password`            | None                   | `TokenResponseModel` item      | Status 202 ACCEPTED |
| [`POST /auth/refresh`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#post-authrefresh) | Refreshes an expired token           | string `expiredToken`, string `refreshToken` | None                   | `TokenResponseModel` item      | Status 202 ACCEPTED |
| [`POST /auth/revoke`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#post-authrevoke)  | Removes the refresh token            | string `token`, string `refreshToken`        | None                   | None                           | Status 200 OK       |

### User endpoints

| **API endpoint**                                                                                                                                     | **Description**              | **Request Header**\* | **Request body**           | **Response body**      | **Status code** |
|------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------|----------------------|----------------------------|------------------------|-----------------|
| [`GET /users/{id}`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#get-usersid)                           | Gets a user                  |                      | None                       | `UserInfoModel` item   | Status 200 OK   |
| [`GET /users/{id}/books`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#get-usersidbooks)                | Gets a users and their books |                      | None                       | `BookInfoModel` array  | Status 200 OK   |
| [`GET /users/{id}/books/{bookId}`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/API-endpoints-in-details#get-usersidbooksbookid) | Get content of a book        |                      | None                       | `UserBookContentModel` | Status 200 OK   |
| [`PUT /users/{id}`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#put-usersid)                           | Updates a user               |                      | `UserUpdateModel` item     | `UserInfoModel` item   | Status 200 OK   |
| [`PUT /users/{id}/books`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/API-endpoints-in-details#put-usersidbooks)                | Updates a user book          |                      | `UserBookUpdateModel` item | `UserBookInfoModel`    | Status 200 OK   |
| [`DELETE /users/{id}`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#delete-usersid)                     | Soft-deletes a user          |                      | None                       | None                   | Status 200 OK   |
| [`DELETE /users/{id}/suspend`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#delete-usersidsuspend)      | Suspends a user              |                      | None                       | None                   | Status 200 OK   |

### Book endpoints

| **API endpoint**                                                                                                                 | **Description**     | **Request Header**\* | **Request body**       | **Response body**     | **Status code**    |
|----------------------------------------------------------------------------------------------------------------------------------|---------------------|----------------------|------------------------|-----------------------|--------------------|
| [`POST /books`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#post-books)            | Adds a book         |                      | `BookCreateModel` item | `BookInfoModel` item  | Status 201 CREATED |
| [`GET /books`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#get-books)              | Gets all books      |                      | `BookQuery` item       | `BookInfoModel` array | Status 200 OK      |
| [`GET /books/{id}`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#get-booksid)       | Gets a book         |                      | None                   | `BookInfoModel` item  | Status 200 OK      |
| [`PUT /books/{id}`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#put-booksid)       | Updates a book      |                      | `BookUpdateModel` item | `BookInfoModel` item  | Status 200 OK      |
| [`DELETE /books/{id}`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#delete-booksid) | Soft-deletes a book |                      | None                   | None                  | Status 200 OK      |

### Publisher endpoints

| **API endpoint**                                                                                                                                               | **Description**          | **Request Header**\* | **Request body**            | **Response body**          | **Status code**    |
|----------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------|----------------------|-----------------------------|----------------------------|--------------------|
| [`POST /publishers`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#post-publishers)                                | Adds a publisher         |                      | `PublisherCreateModel` item | `PublisherInfoModel` item  | Status 201 CREATED |
| [`Get /publishers`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#get-publishers)                                  | Gets all publishers      |                      | `PublisherQuery` item       | `PublisherInfoModel` array | Status 200 OK      |
| [`GET /publishers/{id}`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#get-publishersid)                           | Gets a publisher         |                      | None                        | `PublisherInfoModel` item  | Status 200 OK      |
| [`GET /publishers/{id}/books`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#get-publishersidbooks)                | Gets a publisher's books |                      | None                        | `BookInfoModel` array      | Status 200 OK      |
| [`GET /publishers/{id}/books/{bookId}`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/API-endpoints-in-details#get-publishersidbooksbookid) | Get content of a book    |                      | None                        | `BookContentModel`         | Status 200 OK      |
| [`PUT /publishers/{id}`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#put-publishersid)                           | Updates a publisher      |                      | `PublisherUpdateModel` item | `PublisherInfoModel` item  | Status 200 OK      |
| [`DELETE /publishers/{id}`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#delete-publishersid)                     | Soft-deletes a publisher |                      | None                        | None                       | Status 200 OK      |

### Author endpoint

| **API endpoint**                                                                                                                     | **Description**       | **Request Header**\* | **Request body**         | **Response body**       | **Status code**                     |
|--------------------------------------------------------------------------------------------------------------------------------------|-----------------------|----------------------|--------------------------|-------------------------|-------------------------------------|
| [`POST /authors`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#post-authors)            | Adds a author         |                      | `AuthorCreateModel` item | `AuthorInfoModel` item  | Status 201 CREATED or Status 200 OK |
| [`GET /authors`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#get-authors)              | Gets all author       |                      | None                     | `AuthorInfoModel` array | Status 200 OK                       |
| [`GET /authors/{id}`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#get-authorsid)       | Gets a author         |                      | None                     | `AuthorInfoModel` item  | Status 200 OK                       |
| [`DELETE /authors/{id}`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#delete-authorsid) | Soft-deletes a author |                      | None                     | None                    | Status 200 OK                       |

### Genre endpoint

| **API endpoint**                                                                                                                   | **Description**      | **Request Header**\* | **Request body**        | **Response body**      | **Status code**                     |
|------------------------------------------------------------------------------------------------------------------------------------|----------------------|----------------------|-------------------------|------------------------|-------------------------------------|
| [`POST /genres`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#post-genres)            | Adds a genre         |                      | `GenreCreateModel` item | `GenreInfoModel` item  | Status 201 CREATED or Status 200 OK |
| [`GET /genres`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#get-genres)              | Gets all genres      |                      | None                    | `GenreInfoModel` array | Status 200 OK                       |
| [`GET /genres/{id}`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#get-genresid)       | Gets a genre         |                      | None                    | `GenreInfoModel` item  | Status 200 OK                       |
| [`DELETE /genres/{id}`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#delete-genresid) | Soft-deletes a genre |                      | None                    | None                   | Status 200 OK                       |

### ContentType endpoint

| **API endpoint**    | **Description**       | **Request Header**\* | **Request body** | **Response body**            | **Status code** |
|---------------------|-----------------------|----------------------|------------------|------------------------------|-----------------|
| [`GET /contentTypes`](https://github.com/Mike-Mortensen-Portfolio/PubHub_H6_Final/wiki/Api-endpoints-in-details#contenttype-endpoints) | Gets all contentTypes |                      | None             | `ContentTypeInfoModel` array | Status 200 OK   |

(*) - Whenever there is a this symbol in the **Request Header** it means that all the endpoints will have a string `Bearer` in their request headers.