## Document Revision History
> | Version   | Date            | Message                                                               |
> |-----------|-----------------|-----------------------------------------------------------------------|
> | 1.0       | 2023-10-08      | initial                                                               |
> | 1.1       | 2023-10-18      | edit class diagram and data models                                    |
> | 1.2       | 2023-10-20      | edit API                                                              |
> | 1.3       | 2023-11-05      | edit testing plan                                                     |

## System Design

### System Architecture
![system_architecture](https://github.com/snuhcs-course/swpp-2023-project-team-6/assets/90770637/abd9430a-ea06-4644-a658-891cf41a101b)


### Class Diagrams and Data Models
![Frontend Class Diagram (Light)](https://github.com/snuhcs-course/swpp-2023-project-team-6/assets/29268973/52960bac-4365-4597-8a97-e073171480b3)

![backend class diagram - iter2](https://github.com/snuhcs-course/swpp-2023-project-team-6/assets/29268973/ebe994ed-ec77-44ff-a276-d7e36f5ace14)

![스키마](https://github.com/snuhcs-course/swpp-2023-project-team-6/assets/29268973/6fa84996-1d29-4bdc-a2e2-5bc38e1e062f)

### Implementation Details
#### API Specifications for SpeechBuddy

### User

<code>POST</code> <code><b>/user/signup/</b></code> <code>(creates new user by signing up)</code></summary>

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
> | `400`     | `email`                        | missing input value, blank input, invalid email format, length error(✅len<=50), already taken   |
> | `400`     | `password`                     | missing input value, blank input, length error(✅len>=8)                           |
> | `400`     | `nickname`                     | missing input value, blank input, length error(✅len<=15)                                      |

<code>POST</code> <code><b>/user/validateemail/signup/send/</b></code> <code>(sends verification code for signup via email)</code></summary>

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
> | `400`     | `email`                        | missing input value, blank input, invalid email format, length error(✅len<=50), already taken   |

<code>POST</code> <code><b>/user/validateemail/pw/send/</b></code> <code>(sends verification code for forgot-pw via email)</code></summary>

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
> | `400`     | `email`                 | missing input value, blank input, invalid email format, length error(✅len<=50), no such user w/ the email   |

<code>POST</code> <code><b>/user/validateemail/signup/accept/</b></code> <code>(checks email verification code for signup)</code></summary>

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

<code>POST</code> <code><b>/user/validateemail/pw/accept/</b></code> <code>(checks email verification code for forgot-pw)</code></summary>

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

<code>POST</code> <code><b>/user/login/</b></code> <code>(creates new authorization tokens)</code></summary>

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
> | `400`     | `email`                        | missing input value, blank input, invalid email format, no such user w/ the email  |
> | `400`     | `password`                     | missing input value, blank input, wrong password                                   |

<code>POST</code> <code><b>/user/refresh/</b></code> <code>(refreshes user's authorization tokens)</code></summary>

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

<code>POST</code> <code><b>/user/logout/</b></code> <code>(deletes user's authorization tokens)</code> :lock:</summary>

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

<code>GET</code> <code><b>/user/profile/</b></code> <code>(gets user's profile)</code> :lock:</summary>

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

<code>PATCH</code> <code><b>/user/profile/nickname/</b></code> <code>(changes user's nickname)</code> :lock:</summary>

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
> | `400`     | `nickname`                     | missing input value, blank input, length error(✅len<=15), same as the original nickname|

<code>PATCH</code> <code><b>/user/profile/password/</b></code> <code>(changes user's password)</code> :lock:</summary>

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

<code>POST</code> <code><b>/user/withdraw/</b></code> <code>(deletes user's account)</code> :lock:</summary>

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

***

### Symbol

<code>POST</code> <code><b>/symbol/favorite/backup/</b></code> <code>(backup user's favorite symbols)</code> :lock:</summary>

#### Request

##### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {access}      | user's access token (must be sent with the prefix 'Bearer')           |

##### Body
> ```json
> If not empty,
> [
>   {
>     "id": int  // symbol id
>   },
>   {
>     "id": int
>   }...
> ]
>
>
> If empty,
> []
> ```

#### Response

##### Status Code

Since request body is a list, "message" field is also a list when `id` raises an error

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `400`     | `id`                           | missing input value, blank input, invalid symbol                      |
> | `403`     | `detail`                       | no access token was sent in the header                                |
> | `403`     | `detail`, `code` and `messages`| access token expired; user has to refresh to retrieve a new token     |

<code>GET</code> <code><b>/symbol/favorite/backup/</b></code> <code>(get user's favorite symbols)</code> :lock:</summary>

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


***
### Setting
<code>POST</code> <code><b>/setting/backup/</b></code> <code>(backup user's setting)</code> :lock:</summary>

#### Request

##### Header

> | Key           | Value                | Description                                                           |
> |---------------|----------------------|-----------------------------------------------------------------------|
> | Authorization | Bearer {access}      | user's access token (must be sent with the prefix 'Bearer')           |

##### Body
> ```json
> {
>   "display_mode": int,
>   "default_menu": int
> }
> ```

#### Response

##### Status Code

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `400`     | `display_mode`                 | missing input value, blank input, invalid mode                        |
> | `400`     | `default_menu`                 | missing input value, blank input, invalid menu                        |
> | `403`     | `detail`                       | no access token was sent in the header                                |
> | `403`     | `detail`, `code` and `messages`| access token expired; user has to refresh to retrieve a new token     |


<code>GET</code> <code><b>/setting/backup/</b></code> <code>(get user's setting)</code> :lock:</summary>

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
>   "default_menu": int
> }
> ```

##### Status Code

> | Code      | key of Message                 | Description                                                           |
> |-----------|--------------------------------|-----------------------------------------------------------------------|
> | `200`     | None                           | OK                                                                    |
> | `403`     | `detail`                       | no access token was sent in the header                                |
> | `403`     | `detail`, `code` and `messages`| access token expired; user has to refresh to retrieve a new token     |

***

## Testing Plan
### Test function naming convention
`should (expected behavior) when (state under test)`
<br/>
ex)`should return response with auth token dto when request is valid`()

### Unit Testing & Integration Testing
* Coverage Goal:
  * BackEnd > 80%
* FrameWork:
  * FrontEnd: Android studio JUnit4, MockK
  * BackEnd: pytest

### Acceptance Testing
1. As an infrequent reader, I want to read a summary of the content in the book up to the part I read, so that I can recall what I read last time.
* (Given) The user already logged-in, have some books in “My Library”, and have read some parts of the book.
* (When) the user asks for the summary of the book.
* (Then) the summary is generated for the user.

 
