### Request Pattern

With Proxy: `https://{host}/backend/{module}/{function}`

Without Proxy: `http://{host}:{port}/{module}/{function}`

* **Host:** The host is the ip address or domain name of the server running the REST API.

* **Port:** The port the API is running on. Default is **8080**

* **Module:** The module is the first endpoint and contains functions.

* **Function:** A function is a specified function of the API such as user authentication

---



### Modules

----

#### Common Module

**Endpoint:** `/`

**Description:**

Common functions.



#### Common Module Functions

----

#### Overview Page

**Endpoint:** `/`

**Method:** GET



**Description:**

Display a Overview Page



**Example:**

Request:

```http
GET https://....../
```

Response:

`Running Olivia Backend Version 1.0.0 See the GitHub Wiki for Documentation`

----



#### Healthcheck

**Endpoint:** `/healthcheck`

**Method:** GET



**Description:**

Healthcheck endpoint



**Example:**

Request:

```http
GET https://....../healthcheck
```

Response:

```json
{
    "code": 200,
    "message": "OK",
    "timestamp": "2019-09-22 17:46:02",
    "content": null
}
```

----



#### Display Version

**Endpoint:** `/version`

**Method:** GET



**Description:**

Display the play version



**Example:**

Request:

```http
GET https://....../version
```

Response:

`1.0.0`

------



#### Broker Port

**Endpoint:** `/broker-port`

**Method:** GET



**Description:**

Display the plain broker port



**Example:**

Request:

```http
GET https://....../broker-port
```

Response:

`5672`

----



#### Auth Module

**Endpoint:** `/auth`



**Description:**
Login and registration



#### Auth Module Functions

----



#### Login

**Endpoint:** `/auth/login`

**Method:** POST



**Description:**

Login with an email address and a password.
Displays the access token if authentication succeeds.



**Example:**

Request:

```http
POST https://....../auth/login

{
	"email": "peter.griffin@gmail.com",
	"password":"d04b98f48e8f8bcc15c6ae5ac050801cd6dcfd428fb5f9e65c4e16e7807340fa"
}
```

Response:

```json
{
    "code": 200,
    "message": "AUTHORIZED",
    "timestamp": "2019-09-22 17:46:02",
    "content": "chiMmAEKvtAgQbitqmLCoKtQ2W3DYSWs"
}
```

----



#### Register

**Endpoint:** `/auth/register`

**Method:** POST

**Headers:** `PUBLIC-KEY` : `{first public key}`



**Description:**

Register a new user.



**Example:**

Request:

```http
PUBLIC-KEY: VGhlIHF1aWNrIGJyb3duIGZveCBqdW1wcyBvdmVyIHRoZSBsYXp5.....

POST https://....../auth/register

{
	"username": "leon",
	"email": "leon@gmail.com",
	"password": "d04b98f48e8f8bcc15c6ae5ac050801cd6dcfd428fb5f9e65c4e16e7807340fa"
}
```

Response:

```json
{
    "code": 200,
    "message": "OK",
    "timestamp": "2019-09-22 17:46:02",
    "content": "chiMmAEKvtAgQbitqmLCoKtQ2W3DYSWs"
}
```

----



#### Admin Login

**Endpoint:** `/auth/admin/login`

**Method:** POST



**Description:**

Login with the pre-configured admin user.



**Example:**

Request:

```http
POST https://....../auth/admin/login

{
	"username": "admin",
	"password": "8c6976e5b5410415bde908bd4dee15dfb167a9c873fc4bb8a81f6f2ab448a918"
}
```

Response:

```json
{
    "code": 200,
    "message": "AUTHORIZED",
    "timestamp": "2019-09-22 17:46:02",
    "content": "chiMmAEKvtAgQbitqmLCoKtQ2W3DYSWs"
}
```

----



#### Chat Module

**Endpoint:** `/chat`



**Description:**

Send messages to the queue



## Chat Module Functions



#### Send Message

**Endpoint:** `/chat/send`

**Method:** POST

**Headers:** `ACCESS-TOKEN` : `{sending access token}`



**Description:**

Send a message to a users queue.

The access token must be the sending users one.

Both users have to exist.



**Example:**

```http
ACCESS-TOKEN: chiMmAEKvtAgQbitqmLCoKtQ2W3DYSWs

POST https://....../chat/send

{
	"mid": "4fcc9245-1e2a-4db7-ad5a-66115c4eba96",
	"from": "30c8a188-a220-427e-9a39-24ea3a66f863",
	"to": "0ed3b28f-e200-4dab-8110-0db86d0fcfda",
	"timestamp": "2019-09-22 17:46:02",
	"type": "TEXT",
	"content": "{encrypted message}",
	"cid": "0f3867aa-3b47-4741-96b7-02222081b8bb"
}
```

Response:

```json
{
    "code": 200,
    "message": "OK",
    "timestamp": "2019-09-22 17:46:02",
    "content": null
}
```

----



#### User Module

**Endpoint:** `/user/{function}`

**Description:**

Used to get, update or delete all user related information such as email address, username, profile picture, etc.



#### User Module Functions:

----

#### Get all users

**Endpoint:** `/user/get/all`

**Method:** GET

**Headers:** `ACCESS-TOKEN` : `{admin-access-token}`



**Description:**

Returns all registered users as a json list.



**Example:**:

Request: 

```http
ACCESS-TOKEN: chiMmAEKvtAgQbitqmLCoKtQ2W3DYSWs

GET https://....../user/get/all
```



Response:

```
{
    "code": 200,
    "message": "OK",
    "timestamp": "2019-09-22 17:46:02",
    "content": [
        {
            "uid": "ce454e7b-2dad-4b77-9c34-2fc67a43d95f",
            "username": "toad",
            "email": "toad@webmail.de",
            "profilePicTn": "{BASE64 IMAGE}"
        },
        {
            "uid": "f9b8128f-554d-4666-888f-608b5ada0a15",
            "username": "peter",
            "email": "peter@gmx.com",
            "profilePicTn": "{BASE64 IMAGE}"
        }
    ]
}
```

---



#### Get Own User

**Endpoint:** `/user/get`

**Method:** GET

**Headers:** `ACCESS-TOKEN` : `{users access token}`



**Description:**

Returns the access tokens user in a container.



**Example:**

Request: 

```http
ACCESS-TOKEN: chiMmAEKvtAgQbitqmLCoKtQ2W3DYSWs

GET https://....../user/get
```



Response:

```
{
    "code": 200,
    "message": "OK",
    "timestamp": "2019-09-22 17:46:02",
    "content": {
        "uid": "ce454e7b-2dad-4b77-9c34-2fc67a43d95f",
        "username": "toad",
        "email": "toad@webmail.de",
        "profilePicTn": "{BASE64 IMAGE}"
    }
}
```

---



#### Get Specific User

**Endpoint:** `/user/get/{uid}`

**Method:** GET

**Headers:** `ACCESS-TOKEN ` : `{valid access token}`



**Description:**

Get a specific user by it's uid.



**Example:**

Request: 

```http
ACCESS-TOKEN: chiMmAEKvtAgQbitqmLCoKtQ2W3DYSWs

GET https://....../user/get/ce454e7b-2dad-4b77-9c34-2fc67a43d95f
```



Response:

```json
{
    "code": 200,
    "message": "OK",
    "timestamp": "2019-09-22 17:46:02",
    "content": {
        "uid": "ce454e7b-2dad-4b77-9c34-2fc67a43d95f",
        "username": "toad",
        "profilePicTn": "{BASE64 IMAGE}"
    }
}
```

----



#### Get Public Key

**Endpoint:** `/user/public-key/get/{uid}`

**Method**: GET

**Headers:** `ACCESS-TOKEN` : `{valid access token}`



**Description:**

Get the public key of a user as base64



**Example:**

```http
ACCESS-TOKEN: chiMmAEKvtAgQbitqmLCoKtQ2W3DYSWs

GET https://....../user/public-key/get/ce454e7b-2dad-4b77-9c34-2fc67a43d95f
```



Response:

```json
{
    "code": 200,
    "message": "OK",
    "timestamp": "2019-09-22 17:46:02",
    "content": "VGhlIHF1aWNrIGJyb3duIGZveCBqdW1wcyBvdmVyIHRoZSBsYXp5....."
}
```

----



#### Update Public Key

**Endpoint:** `/user/public-key/update`

**Method:** PUT

**Headers:** 

- `PUBLIC-KEY` : `{new-public-key}`
- `ACCESS-TOKEN` : `{users access token}`



**Description:**

Update the public key of your own user



**Example:**

Request:

```http
ACCESS-TOKEN: chiMmAEKvtAgQbitqmLCoKtQ2W3DYSWs
PUBLIC-KEY: VGhlIHF1aWNrIGJyb3duIGZveCBqdW1wcyBvdmVyIHRoZSBsYXp5.....

PUT https://....../user/public-key/update
```

Response:

```json
{
    "code": 200,
    "message": "OK",
    "timestamp": "2019-09-22 17:46:02",
    "content": null
}
```






#### Search Users By Username

**Endpoint:** `/user/search/{username}`

**Method:** GET

**Headers:** `ACCESS-TOKEN` : `{valid access token}`



**Description:**

Returns a list of public users in a container. The access token needs to be a valid one.

The search is limited to 100 entities.



**Example:**

Request: 

```http
ACCESS-TOKEN: chiMmAEKvtAgQbitqmLCoKtQ2W3DYSWs

GET https://....../user/search/leo
```

Response:

```
{
    "code": 200,
    "message": "OK",
    "timestamp": "2019-09-22 17:46:02",
    "content": [
        {
            "uid": "ce454e7b-2dad-4b77-9c34-2fc67a43d95f",
            "username": "leon",
            "profilePicTn": "{BASE64 IMAGE}"
        },
        {
            "uid": "f9b8128f-554d-4666-888f-608b5ada0a15",
            "username": "leonardo",
            "profilePicTn": "{BASE64 IMAGE}"
        }
    ]
}
```

---



#### Update User

**Endpoint:** `/users/update`

**Method:** PUT

**Headers:** `ACCESS-TOKEN` : `{users access token}`



**Description:**

Updated the access tokens user. If a new password is provided, the response's content will be a new access token.

You **cannot** change your `uid`or your `username`.



**Example:**

Request: ``

```http
ACCESS-TOKEN: chiMmAEKvtAgQbitqmLCoKtQ2W3DYSWs

PUT https://....../user/update

{
    "email": "newmail@gmail.com",
    "password": "d04b98f48e8f8bcc15c6ae5ac050801cd6dcfd428fb5f9e65c4e16e7807340fa"
}
```

Response: 200 OK

```
{
    "code": 200,
    "message": "OK",
    "timestamp": "2019-09-22 17:46:02",
    "content": "chiMmAEKvtAgQbitqmLCoKtQ2W3DYSWs"
}
```

---



#### Delete User

**Endpoint:** `/user/delete`

**Method:** DELETE

**Headers:** `ACCESS-TOKEN` : `{users access token}`



**Description:**

Delete the access tokens user.



**Example:**

Request: 

```http
ACCESS-TOKEN: chiMmAEKvtAgQbitqmLCoKtQ2W3DYSWs

DELETE https://....../user/delete
```

Response: 200 OK

```
{
    "code": 200,
    "message": "OK",
    "timestamp": "2019-09-22 17:46:02",
    "content":  null
}
```

---



#### Check Username

**Endpoint:** `/user/check/username/{username}`

**Method:** GET

**Headers:** `ACCESS-TOKEN ` : `{valid access token}`



**Description:**

Check if a username is already taken.

Responses can be: `FREE`, `TAKEN` or `TAKEN_BY_YOU`.



**Example:**

Request: 

```http
ACCESS-TOKEN: chiMmAEKvtAgQbitqmLCoKtQ2W3DYSWs

GET https://....../user/check/username/therock
```

Response: 200 OK

```
{
    "code": 200,
    "message": "FREE",
    "timestamp": "2019-09-22 17:46:02",
    "content":  null
}
```

---



#### Check Email

**Endpoint:** `/user/check/email/{email}`

**Method:** GET

**Headers:** `ACCESS-TOKEN ` : `{valid access token}`



**Description:**

Check if an email address is already taken. Same as Check User.

Responses can be: `FREE`, `TAKEN` or `TAKEN_BY_YOU`.



**Example:**

Request: 

```http
ACCESS-TOKEN: chiMmAEKvtAgQbitqmLCoKtQ2W3DYSWs

GET https://....../user/check/email/barney@stinson.com
```

Response: 200 OK

```
{
    "code": 200,
    "message": "TAKEN",
    "timestamp": "2019-09-22 17:46:02",
    "content":  null
}
```

---



### Get Profile Picture

**Endpoint:** `/user/get/profile-pic/{uid}`

**Method:** GET

**Headers:** `ACCESS-TOKEN` : `{valid access token}`



**Description:**

Get the full profile picture from a user. The access token must be a valid one.



**Example:**

Request: 

```http
ACCESS-TOKEN: chiMmAEKvtAgQbitqmLCoKtQ2W3DYSWs

GET https://....../users/get/profile-pic/2670f11b-0f83-4216-bafa-cd438b317406
```

Response: 200 OK

```
{
    "code": 200,
    "message": "OK",
    "timestamp": "2019-09-22 17:46:02",
    "content":  "{BASE64 IMAGE}"
}
```

----



### Objects

**Container:**

| Name | Type | Summary |
| --------- | ----------------- | -------------------------- |
| code | string | The http status code |
| message | string | A response message |
| timestamp | string | A timestamp |
| content | variable (Object) | The main content requestet |

**User**

| Name | Type | Summary |
| ------------ | ------ | --------------------------------------- |
| uid | string | The users id |
| username | string | The users username |
| email | string | The users email address |
| password | string | Password as SHA-256 hex string |
| profilePic | string | The profile picture as Base64 |
| profilePicTn | string | the profile picture thumbnail as Base64 |

**PublicUser**

| Name | Type | Summary |
| ------------ | ------ | --------------------------------------- |
| uid | string | The users id |
| username | string | The users username |
| profilePicTn | string | the profile picture thumbnail as Base64 |

**Message**

| Name | Type | Summary |
| --------- | ------ | ------------------------------------- |
| mid | string | The messages id |
| cid | string | The corresponding cid |
| from | string | The id from the sending user |
| to | string | The id from the receiving user |
| type | string | The type of message |
| timestamp | string | A timestamp \| Format: yyyy-MM-dd hh:mm:ss |
| content | string | The messages binary content as Base64 |
