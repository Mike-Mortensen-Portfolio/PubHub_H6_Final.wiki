| **Code** | **Key**                    | **Description**                                                                                                                          |
|----------|----------------------------|------------------------------------------------------------------------------------------------------------------------------------------|
| 0x00001  | NO_CONNECTION              | Often occurs on a 500 Internal Server error or simply no network connection.                                                             |
| 0x00002  | INVALID_TOKEN              | Occurs when an invalid token is being used.                                                                                              |
| 0x00003  | UNAUTHORIZED               | User does not have access to the requested ressource. This would often be because the user is not signed in.                             |
| 0x00004  | NOT_FOUND                  | The requested ressource is not found.                                                                                                    |
| 0x00005  | COULDNT_SET_SECURE_STORAGE | Happens whenever secure storage rejects access.                                                                                          |
| 0x00006  | UNPROCESSABLE_ENTITY       | Something on the server went wrong when processing the entity. This is most likely because a subpart of the request couldn't be located. |
| 0x00007  | BAD_REQUEST                | Occurs when a malformed request is sent to the server.                                                                                   |
| 0x00008  | CONFLICT                   | Occurs when there's a duplicate of the entity.                                                                                           |
| 0x00009  | TOO_MANY_REQUESTS          | Occurs when our rate limit exceeds and there has been made too many concurrent requests to the API.                                      |