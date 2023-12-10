## API Specifications for SpeechBuddy

Template adopted from: https://gist.github.com/azagniotov/a4b16faf0febd12efbc6c3d7370383a6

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
> | `400`     | `email`                        | missing input value, blank input, invalid email format, length error(✅len<=50)|
> | `400`     | `already_taken`                | email is already taken by another user    |
> | `400`     | `password`                     | missing input value, blank input             |
> | `400`     | `short_pw`                     | short password length(✅len>=8)    |
> | `400`     | `nickname`                     | missing input value, blank input, length error(✅len<=15)                                      |

</details>

<details>
 <summary><code>POST</code> <code><b>/user/validateemail/signup/send/</b></code> <code>(sends verification code for signup via email)</code></summary>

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
> | `200`     | None                           | N/A (successfully sent)                                               |
> | `400`     | `email`                        | missing input value, blank input, invalid email format, length error(✅len<=50)|
> | `400`     | `already_taken`             | email is already taken by another user   |

</details>

<details>
 <summary><code>POST</code> <code><b>/user/validateemail/pw/send/</b></code> <code>(sends verification code for forgot-pw via email)</code></summary>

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
> | `200`     | None                           | N/A (successfully sent)                                               |
> | `400`     | `email`                 | missing input value, blank input, invalid email format, length error(✅len<=50)|
> | `400`     | `no_user`               | no such user w/ the email   |

</details>

<details>
 <summary><code>POST</code> <code><b>/user/validateemail/signup/accept/</b></code> <code>(checks email verification code for signup)</code></summary>

#### Request

##### Header

> | Key       | Value     | Description                                                           |
> |-----------|-----------|-----------------------------------------------------------------------|
> | None      | None      | N/A                                                                   |

##### Body
> ```json
> {
>   "email": "string", // should be automatically set by frontend! not by a user!
>   "code": "string"
> }
> ```

#### Response

##### Status Code

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | N/A (successfully checked)                                            |
> | `400`     | `email`                | missing input value, blank input, invalid email format, length error(✅len<=50)|
> | `400`     | `code`                 | missing input value, blank input, length error(✅len==6) |
> | `400`     | `fail`                 | wrong code |

</details>

<details>
 <summary><code>POST</code> <code><b>/user/validateemail/pw/accept/</b></code> <code>(checks email verification code for forgot-pw)</code></summary>

#### Request

##### Header

> | Key       | Value     | Description                                                           |
> |-----------|-----------|-----------------------------------------------------------------------|
> | None      | None      | N/A                                                                   |

##### Body
> ```json
> {
>   "email": "string", // should be automatically set by frontend! not by a user!
>   "code": "string"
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
> | `200`     | None                           | N/A (successfully checked)                                            |
> | `400`     | `email`                | missing input value, blank input, invalid email format, length error(✅len<=50)|
> | `400`     | `code`                 | missing input value, blank input, length error(✅len==6) |
> | `400`     | `fail`                 | wrong code |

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
> | `400`     | `email`                        | missing input value, blank input, invalid email format|
> | `400`     | `wrong_email`                  | no such user w/ the email  |
> | `400`     | `password`                     | missing input value, blank input                                   |
> | `400`     | `wrong_password`               | wrong password for the email  |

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
> | `400`     | `refresh`                      | missing input value, blank input                                      |
> | `401`     | `detail` and `code`            | refresh token expired; user has to attempt a new login                |

</details>

<details>
 <summary><code>POST</code> <code><b>/user/logout/</b></code> <code>(deletes user's authorization tokens)</code> :lock:</summary>

#### Request

##### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {access} | user's access token (must be sent with the prefix 'Bearer')           |

##### Body
> ```json
> {
>   "refresh": "string"
> }
> ```

#### Response

##### Status Code

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `400`     | `refresh`                      | missing input value, blank input                                      |
> | `403`     | `detail`                       | no access token was sent in the header                                |
> | `403`     | `detail`, `code` and `messages`| access token expired; user has to refresh to retrieve a new token     |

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
>     "id": int,
>     "email": "string",
>     "nickname": "string"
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
 <summary><code>PATCH</code> <code><b>/user/profile/nickname/</b></code> <code>(changes user's nickname)</code> :lock:</summary>

#### Request

##### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {access}      | user's access token (must be sent with the prefix 'Bearer')           |

##### Body
> ```json
> {
>   "nickname": "string"
> }
> ```

#### Response

##### Status Code

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | Successfully changed                                                  |
> | `400`     | `nickname`                     | missing input value, blank input, length error(✅len<=15) |
> | `400`     | `same`                         | same as the original nickname |

</details>

<details>
 <summary><code>PATCH</code> <code><b>/user/profile/password/</b></code> <code>(changes user's password)</code> :lock:</summary>

#### Request

##### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {access}      | user's access token (must be sent with the prefix 'Bearer')           |

##### Body
> ```json
> {
>   "password": "string"
> }
> ```

#### Response

##### Status Code

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | Successfully changed                                                  |
> | `400`     | `password`                     | missing input value, blank input, length error(✅len>=8)              |
> | `400`     | `short_pw`                 | short password length(✅len>=8)    |

</details>

<details>
 <summary><code>POST</code> <code><b>/user/withdraw/</b></code> <code>(deletes user's account)</code> :lock:</summary>

#### Request

##### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {access} | user's access token (must be sent with the prefix 'Bearer')           |

##### Body
> ```json
> {
>   "refresh": "string"  // to be revoked
> }
> ```

#### Response

##### Status Code

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK (successfully deleted)                                                     |
> | `400`     | `refresh`                      | missing input value, blank input                                      |
> | `403`     | `detail`                       | no access token was sent in the header                                |
> | `403`     | `detail`, `code` and `messages`| access token expired; user has to refresh to retrieve a new token     |

</details>

***

### Symbol

<details>
 <summary><code>POST</code> <code><b>/symbol/favorite/backup/</b></code> <code>(backup user's favorite symbols)</code> :lock:</summary>

#### Request

##### Params
> | name  | Type      | Datatype                                | Description                 |
> |-------|-----------|-----------------------------------------|-----------------------------|
> | id    | optional  | string                                     |favorite symbol ids|
e.g. /symbol/favorite/backup/?id=18,1,2

##### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {access}      | user's access token (must be sent with the prefix 'Bearer')           |


#### Response

##### Status Code

Since multiple parameters can be passed, "message" field is also a list when `id` raises an error

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `400`     | `id`                           | missing input value, blank input, no such symbol                      |
> | `400`     | `not_mine`                     | the requested symbol is created by another user             |
> | `403`     | `detail`                       | no access token was sent in the header                                |
> | `403`     | `detail`, `code` and `messages`| access token expired; user has to refresh to retrieve a new token     |

</details>

<details>
 <summary><code>GET</code> <code><b>/symbol/favorite/backup/</b></code> <code>(get user's favorite symbols)</code> :lock:</summary>

#### Request

##### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {access}      | user's access token (must be sent with the prefix 'Bearer')           |

#### Response

> ```javascript
> {
>   "results": [
>     {
>       "id": int  // symbol id
>     },
>     {
>       "id": int
>     }...
>   ]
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
 <summary><code>POST</code> <code><b>/symbol/backup/</b></code> <code>(backup user's symbol)</code> :lock:</summary>

#### Request

##### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {access}      | user's access token (must be sent with the prefix 'Bearer')           |

##### Body
> ```
> multipart/form-data
>
> "text" : string
> "category" : int
> "image" : image file
>
> ```

#### Response

> ```javascript
> {
>   "id": int  // symbol id
> }
> ```


##### Status Code


> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `400`     | `text`                         | missing input value, blank input                      |
> | `400`     | `long_text`                    | word text is too long                  |
> | `400`     | `category`                     | missing input value, blank input, invalid category                    |
> | `400`     | `image`                        | missing input value                  |
> | `403`     | `detail`                       | no access token was sent in the header                                |
> | `403`     | `detail`, `code` and `messages`| access token expired; user has to refresh to retrieve a new token     |

</details>

<details>
 <summary><code>GET</code> <code><b>/symbol/</b></code> <code>(get all of the user's valid custom symbols)</code> :lock:</summary>

#### Request

##### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {access}      | user's access token (must be sent with the prefix 'Bearer')           |

#### Response

> ```javascript
>{
>    "my_symbols": [
>        {
>            "id": int,
>            "text": string,
>            "category": int,
>            "image": string(image url),
>            "created_at": string(datetime)
>        },
>        {
>            "id": int,
>            "text": string,
>            "category": int,
>            "image": string(image url),
>            "created_at": string(datetime)
>        }...
>    ]
>}
> ```

##### Status Code

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `403`     | `detail`                       | no access token was sent in the header                                |
> | `403`     | `detail`, `code` and `messages`| access token expired; user has to refresh to retrieve a new token     |

</details>

<details>
 <summary><code>GET</code> <code><b>/symbol/int:pk/</b></code> <code>(get user's specific custom symbol)</code> :lock:</summary>
 
 pk is the symbol_id(int)

#### Request

##### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {access}      | user's access token (must be sent with the prefix 'Bearer')           |

#### Response

> ```javascript
>{
>    "my_symbol": {
>       "id": int, // same as the pk value
>       "text": string,
>       "category": int,
>       "image": string(image url),
>       "created_at": string(datetime)
>     }
>}
> ```

##### Status Code

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `400`     | `pk`                           | no such symbol                                         |
> | `400`     | `not_mine`                     | the requested symbol is created by another user                         |
> | `400`     | `invalid`                      | the symbol is not valid yet(is_valid==False)                       |
> | `403`     | `detail`                       | no access token was sent in the header                                |
> | `403`     | `detail`, `code` and `messages`| access token expired; user has to refresh to retrieve a new token     |

</details>

<details>
 <summary><code>POST</code> <code><b>/symbol/enable/</b></code> <code>(backup user's custom symbols list(validate and delete))</code> :lock:</summary>

#### Request

##### Params
> | name  | Type      | Datatype                                | Description                 |
> |-------|-----------|-----------------------------------------|-----------------------------|
> | id    | optional  | string                                     | custom symbol ids|
e.g. /symbol/enable/?id=18,1,2

##### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {access}      | user's access token (must be sent with the prefix 'Bearer')           |


#### Response

##### Status Code

Since multiple parameters can be passed, "message" field is also a list when `id` raises an error

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `400`     | `id`                           | missing input value, blank input, no such symbol, default symbol      |
> | `400`     | `not_mine`                     | the requested symbol is created by another user           |
> | `403`     | `detail`                       | no access token was sent in the header                                |
> | `403`     | `detail`, `code` and `messages`| access token expired; user has to refresh to retrieve a new token     |

</details>



***
### Setting

<details>
 <summary><code>POST</code> <code><b>/setting/backup/</b></code> <code>(backup user's setting)</code> :lock:</summary>

#### Request

##### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {access}      | user's access token (must be sent with the prefix 'Bearer')           |

##### Body
> ```json
> {
>   "display_mode": int,
>   "default_menu": int,
>   "auto_backup": int
> }
> ```

#### Response

##### Status Code

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `400`     | `display_mode`                 | missing input value, blank input, invalid mode                        |
> | `400`     | `default_menu`                 | missing input value, blank input, invalid menu                        |
> | `400`     | `auto_backup`                 | missing input value, blank input, invalid auto_backup                        |
> | `403`     | `detail`                       | no access token was sent in the header                                |
> | `403`     | `detail`, `code` and `messages`| access token expired; user has to refresh to retrieve a new token     |

</details>

<details>
 <summary><code>GET</code> <code><b>/setting/backup/</b></code> <code>(get user's setting)</code> :lock:</summary>

#### Request

##### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {access}      | user's access token (must be sent with the prefix 'Bearer')           |

#### Response

##### Body

> ```javascript
> {
>   "display_mode": int,
>   "default_menu": int,
>   "auto_backup" : int,
>   "updated_at" : string(%Y-%m-%d)
> }
> ```

##### Status Code

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `403`     | `detail`                       | no access token was sent in the header                                |
> | `403`     | `detail`, `code` and `messages`| access token expired; user has to refresh to retrieve a new token     |

</details>

***
### Weight Table

<details>
 <summary><code>POST</code> <code><b>/weight/backup/</b></code> <code>(backup user's weight table)</code> :lock:</summary>

#### Request

##### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {access}      | user's access token (must be sent with the prefix 'Bearer')           |

##### Body
> ```javascript
> {
>  "weight_table": [
>    {
>      "id": int  // symbol id
>      "weight": string!!!! not a list!!!
>    },
>    {
>      "id": int
>      "weight": string
>    }...
>  ]
> }
> ```


##### Status Code


> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `400`     | `id`                           | missing input value, blank input, no such symbol                      |
> | `400`     | `not_mine`                     | the requested symbol is created by another user             |
> | `403`     | `detail`                       | no access token was sent in the header                                |
> | `403`     | `detail`, `code` and `messages`| access token expired; user has to refresh to retrieve a new token     |

</details>

<details>
 <summary><code>GET</code> <code><b>/weight/backup/</b></code> <code>(get user's weight table)</code> :lock:</summary>

#### Request

##### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {access}      | user's access token (must be sent with the prefix 'Bearer')           |

#### Response

##### Body

> ```javascript
> {
>  "weight_table": [
>    {
>      "id": int  // symbol id
>      "weight": string!!!! not a list!!!
>    },
>    {
>      "id": int
>      "weight": string
>    }...
>  ]
> }
> ```

##### Status Code

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `403`     | `detail`                       | no access token was sent in the header                                |
> | `403`     | `detail`, `code` and `messages`| access token expired; user has to refresh to retrieve a new token     |

</details>
