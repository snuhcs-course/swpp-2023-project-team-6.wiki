## API Specifications for SpeechBuddy

- Template adopted from: https://gist.github.com/azagniotov/a4b16faf0febd12efbc6c3d7370383a6

***

### User

<details>
 <summary><code>POST</code> <code><b>/user/signup/</b></code> <code>(creates new user by signing up)</code></summary>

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

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `201`     | None                           | Successfully created                                                                   |
> | `400`     | `email`                        | missing input value, invalid email format, length error(✅len<=50), already taken   |
> | `400`     | `password`                     | missing input value, length error(✅len>=8)                           |
> | `400`     | `nickname`                     | missing input value, length error(✅len<=15)                                      |

</details>

<details>
 <summary><code>POST</code> <code><b>/user/login/</b></code> <code>(creates new authorization tokens)</code></summary>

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
>   "access": "string",
>   "refresh": "string"
> }
> ```

##### Status Code

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `400`     | `email`                        | missing input value, invalid email format, no such user w/ the email  |
> | `400`     | `password`                     | missing input value, wrong password                                   |

</details>

<details>
 <summary><code>POST</code> <code><b>/user/refresh/</b></code> <code>(refreshes user's authorization tokens)</code></summary>

#### Request

##### Header

> | Key       | Value     | Description                                                           |
> |-----------|-----------|-----------------------------------------------------------------------|
> | None      | None      | N/A                                                                   |

##### Body
> ```json
> {
>   "refresh": "string"
> }
> ```

#### Response

##### Body
> ```json
> {
>   "access": "string"
> }
> ```

##### Status Code

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `400`     | `refresh`                      | missing input value                                                   |
> | `401`     | `detail` and `code`            | refresh token expired; user has to attempt a new login                |

</details>

<details>
 <summary><code>POST</code> <code><b>/user/logout/</b></code> <code>(deletes user's authorization tokens)</code> :lock:</summary>

#### Request

##### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {access} | user's access token (must be sent with the prefix 'Bearer')           |

#### Response

##### Status Code

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `403`     | `detail`                       | no access token was sent in the header                                |
> | `403`     | `detail`, `code` and `messages`| access token expired; user has to refresh to retrieve a new token     |

</details>

<details>
 <summary><code>POST</code> <code><b>/user/checkemail/</b></code> <code>(checks for email address duplicates)</code></summary>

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

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `400`     | `email`                        | missing input value, invalid email format, length error(✅len<=50), already taken   |

</details>

<details>
 <summary><code>GET</code> <code><b>/user/profile/</b></code> <code>(gets user's profile)</code> :lock:</summary>

#### Request

##### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {access}      | user's access token (must be sent with the prefix 'Bearer')           |

#### Response

##### Body

> ```javascript
> {
>   "user": {
>     "id": int,
>     "email": "string",
>     "nickname": "string",
>     "email_verified": bool,
>     "updated_at": timestamp
>     ... // more fields to be added later
>   }
> }
> ```

##### Status Code

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `403`     | `detail`                       | no access token was sent in the header                                |
> | `403`     | `detail`, `code` and `messages`| access token expired; user has to refresh to retrieve a new token     |

</details>

<details>
 <summary><code>POST</code> <code><b>/user/changepw/ (To be modified) </b></code> <code>(changes password)</code> :lock:</summary>

#### Request

##### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {access} | user's access token (must be sent with the prefix 'Bearer')           |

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