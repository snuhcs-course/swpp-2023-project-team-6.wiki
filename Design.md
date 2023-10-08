## Document Revision History

## System Design

### System Architecture
![system_architecture](https://github.com/snuhcs-course/swpp-2023-project-team-6/assets/90770637/abd9430a-ea06-4644-a658-891cf41a101b)

### Class Diagrams and Data Models
![frontend_classdiagram](https://github.com/snuhcs-course/swpp-2023-project-team-6/assets/144990005/5ce00f34-7096-4e98-856b-f3112a846896)

![backend class diagram](https://github.com/snuhcs-course/swpp-2023-project-team-6/assets/90770637/01fbd289-dd09-4f7d-a067-af98dba51ca7)

![스키마 5차 수정(email_verification table 추가)_2](https://github.com/snuhcs-course/swpp-2023-project-team-6/assets/90770637/5db0fe72-0456-4612-a2af-d116090f9324)

### Implementation Details
#### API Specifications for SpeechBuddy

- Template adopted from: https://gist.github.com/azagniotov/a4b16faf0febd12efbc6c3d7370383a6

***

#### User

<details>
 <summary><code>POST</code> <code><b>/user/signup/</b></code> <code>(creates new user by signing up)</code></summary>

##### Request

###### Header

> | Key       | Value     | Description                                                           |
> |-----------|-----------|-----------------------------------------------------------------------|
> | None      | None      | N/A                                                                   |

###### Body
> ```json
> {
>   "email": "string",
>   "password": "string",
>   "nickname": "string"
> }
> ```

##### Response

###### Status Code

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `201`     | None                           | Successfully created                                                                   |
> | `400`     | `email`                        | missing input value, blank input, invalid email format, length error(✅len<=50), already taken   |
> | `400`     | `password`                     | missing input value, blank input, length error(✅len>=8)                           |
> | `400`     | `nickname`                     | missing input value, blank input, length error(✅len<=15)                                      |

</details>

<details>
 <summary><code>POST</code> <code><b>/user/validateemail/send/</b></code> <code>(sends verification code via email)</code></summary>

##### Request

###### Header

> | Key       | Value     | Description                                                           |
> |-----------|-----------|-----------------------------------------------------------------------|
> | None      | None      | N/A                                                                   |

###### Body
> ```json
> {
>   "email": "string"
> }
> ```

##### Response

###### Status Code

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | N/A (successfully sent)                                               |
> | `400`     | `email`                        | missing input value, blank input, invalid email format, length error(✅len<=50), already taken   |

</details>

<details>
 <summary><code>POST</code> <code><b>/user/validateemail/accept/</b></code> <code>(checks email verification code)</code></summary>

##### Request

###### Header

> | Key       | Value     | Description                                                           |
> |-----------|-----------|-----------------------------------------------------------------------|
> | None      | None      | N/A                                                                   |

###### Body
> ```json
> {
>   "email": "string", // should be automatically set by frontend! not by a user!
>   "code": "string"
> }
> ```

##### Response

###### Status Code

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | N/A (successfully checked)                                            |
> | `400`     | `email`                | missing input value, blank input, invalid email format, length error(✅len<=50), already taken|
> | `400`     | `code`                 | missing input value, blank input, length error(✅len==6) |
> | `400`     | `fail`                 | wrong code |

</details>

<details>
 <summary><code>POST</code> <code><b>/user/login/</b></code> <code>(creates new authorization tokens)</code></summary>

##### Request

###### Header

> | Key       | Value     | Description                                                           |
> |-----------|-----------|-----------------------------------------------------------------------|
> | None      | None      | N/A                                                                   |

###### Body
> ```json
> {
>   "email": "string",
>   "password": "string"
> }
> ```

##### Response

###### Body
> ```json
> {
>   "access": "string",
>   "refresh": "string"
> }
> ```

###### Status Code

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `400`     | `email`                        | missing input value, blank input, invalid email format, no such user w/ the email  |
> | `400`     | `password`                     | missing input value, blank input, wrong password                                   |

</details>

<details>
 <summary><code>POST</code> <code><b>/user/refresh/</b></code> <code>(refreshes user's authorization tokens)</code></summary>

##### Request

###### Header

> | Key       | Value     | Description                                                           |
> |-----------|-----------|-----------------------------------------------------------------------|
> | None      | None      | N/A                                                                   |

###### Body
> ```json
> {
>   "refresh": "string"
> }
> ```

##### Response

###### Body
> ```json
> {
>   "access": "string"
> }
> ```

###### Status Code

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `400`     | `refresh`                      | missing input value, blank input                                      |
> | `401`     | `detail` and `code`            | refresh token expired; user has to attempt a new login                |

</details>

<details>
 <summary><code>POST</code> <code><b>/user/logout/</b></code> <code>(deletes user's authorization tokens)</code> :lock:</summary>

##### Request

##### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {access} | user's access token (must be sent with the prefix 'Bearer')           |

###### Body
> ```json
> {
>   "refresh": "string"
> }
> ```

##### Response

###### Status Code

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `400`     | `refresh`                      | missing input value, blank input                                      |
> | `403`     | `detail`                       | no access token was sent in the header                                |
> | `403`     | `detail`, `code` and `messages`| access token expired; user has to refresh to retrieve a new token     |

</details>

<details>
 <summary><code>GET</code> <code><b>/user/profile/</b></code> <code>(gets user's profile)</code> :lock:</summary>

##### Request

###### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {access}      | user's access token (must be sent with the prefix 'Bearer')           |

##### Response

###### Body

> ```javascript
> {
>   "user": {
>     "id": int,
>     "email": "string",
>     "nickname": "string",
>     "updated_at": timestamp
>     ... // more fields to be added later
>   }
> }
> ```

###### Status Code

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `403`     | `detail`                       | no access token was sent in the header                                |
> | `403`     | `detail`, `code` and `messages`| access token expired; user has to refresh to retrieve a new token     |

</details>

<details>
 <summary><code>PATCH</code> <code><b>/user/profile/nickname/</b></code> <code>(changes user's nickname)</code> :lock:</summary>

##### Request

###### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {access}      | user's access token (must be sent with the prefix 'Bearer')           |

###### Body
> ```json
> {
>   "nickname": "string"
> }
> ```

##### Response

###### Status Code

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | Successfully changed                                                  |
> | `400`     | `nickname`                     | missing input value, blank input, length error(✅len<=15), same as the original nickname|

</details>

<details>
 <summary><code>PATCH</code> <code><b>/user/profile/password/</b></code> <code>(changes user's password)</code> :lock:</summary>

##### Request

###### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {access}      | user's access token (must be sent with the prefix 'Bearer')           |

###### Body
> ```json
> {
>   "password": "string"
> }
> ```

##### Response

###### Status Code

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | Successfully changed                                                  |
> | `400`     | `password`                     | missing input value, blank input, length error(✅len>=8)              |

</details>

***

#### Symbol

## Testing Plan