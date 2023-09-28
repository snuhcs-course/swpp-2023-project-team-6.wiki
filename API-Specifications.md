## API Specifications for SpeechBuddy

- Template adopted from: https://gist.github.com/azagniotov/a4b16faf0febd12efbc6c3d7370383a6

***

### User

<details>
 <summary><code>POST</code> <code><b>/user/signup</b></code> <code>(creates new user by signing up)</code></summary>

#### Request

##### Header

> | Key       | Value     | Description                                                           |
> |-----------|-----------|-----------------------------------------------------------------------|
> | None      | None      | N/A                                                                   |

##### Body
> ```json
> {
>   "email": "string",
>   "password": "string",
>   "nickname": "string"
> }
> ```

#### Response

##### Status Code

> | Code      | Message                        | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `201`     | None                           | N/A                                                                   |
> | `400`     | `wrong input`                  | (one or more input fields are missing or given with the wrong type)   |
> | `400`     | `password unavailable`         | (the length of the password doesn't meet the requirements)            |
> | `409`     | `email address unavailable`    | (email address is already taken)                                      |

</details>

<details>
 <summary><code>POST</code> <code><b>/user/login</b></code> <code>(creates new authorization tokens)</code></summary>

#### Request

##### Header

> | Key       | Value     | Description                                                           |
> |-----------|-----------|-----------------------------------------------------------------------|
> | None      | None      | N/A                                                                   |

##### Body
> ```json
> {
>   "email": "string",
>   "password": "string"
> }
> ```

#### Response

##### Body
> ```json
> {
>   "accessToken": "string",
>   "refreshToken": "string"
> }
> ```

##### Status Code

> | Code      | Message                        | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `400`     | `wrong email address`          | (there is no user signed up with this email address)                  |
> | `400`     | `wrong password`               | (the password doesn't match that of the user with this email address) |

</details>

<details>
 <summary><code>POST</code> <code><b>/user/refresh</b></code> <code>(refreshes user's authorization tokens)</code></summary>

#### Request

##### Header

> | Key       | Value     | Description                                                           |
> |-----------|-----------|-----------------------------------------------------------------------|
> | None      | None      | N/A                                                                   |

##### Body
> ```json
> {
>   "accessToken": "string",
>   "refreshToken": "string"
> }
> ```

#### Response

##### Body
> ```json
> {
>   "accessToken": "string",
>   "refreshToken": "string"
> }
> ```

##### Status Code

> | Code      | Message                        | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `400`     | `wrong input`                  | (one or more input fields are missing or given with the wrong type)   |
> | `401`     | `refresh token expired`        | (refresh token expired; user has to attempt a new login)              |

</details>

<details>
 <summary><code>POST</code> <code><b>/user/logout</b></code> <code>(deletes user's authorization tokens)</code> :lock:</summary>

#### Request

##### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {accessToken} | user's access token (must be sent with the prefix 'Bearer')           |

#### Response

##### Status Code

> | Code      | Message                        | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `400`     | `no access token`              | (no access token was sent in the header)                              |
> | `401`     | `access token expired`         | (access token expired; user has to refresh to retrieve a new token)   |

</details>

<details>
 <summary><code>GET</code> <code><b>/user/checkemail</b></code> <code>(checks for email address duplicates)</code></summary>

#### Request

##### Header

> | Key       | Value     | Description                                                           |
> |-----------|-----------|-----------------------------------------------------------------------|
> | None      | None      | N/A                                                                   |

##### Body
> ```json
> {
>   "email": "string"
> }
> ```

#### Response

##### Status Code

> | Code      | Message                        | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `400`     | `wrong input`                  | (one or more input fields are missing or given with the wrong type)   |
> | `409`     | `email address unavailable`    | (email address is already taken)                                      |

</details>

<details>
 <summary><code>GET</code> <code><b>/user/profile</b></code> <code>(gets user's profile)</code> :lock:</summary>

#### Request

##### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {accessToken} | user's access token (must be sent with the prefix 'Bearer')           |

#### Response

##### Body

> ```javascript
> {
>   "user": {
>     "email": "string",
>     "nickname": "string",
>     ... // more fields to be added later
>   }
> }
> ```

##### Status Code

> | Code      | Message                        | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `400`     | `no access token`              | (no access token was sent in the header)                              |
> | `401`     | `access token expired`         | (access token expired; user has to refresh to retrieve a new token)   |

</details>

<details>
 <summary><code>POST</code> <code><b>/user/changepw</b></code> <code>(changes password)</code> :lock:</summary>

#### Request

##### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {accessToken} | user's access token (must be sent with the prefix 'Bearer')           |

##### Body

> ```json
> {
>   "password": "string"
> }
> ```

#### Response

##### Status Code

> | Code      | Message                        | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `400`     | `wrong input`                  | (one or more input fields are missing or given with the wrong type)   |
> | `400`     | `password unavailable`         | (the length of the password doesn't meet the requirements)            |
> | `400`     | `no access token`              | (no access token was sent in the header)                              |
> | `401`     | `access token expired`         | (access token expired; user has to refresh to retrieve a new token)   |

</details>

***

### Symbol