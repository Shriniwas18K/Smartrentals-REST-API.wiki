#### User Management

##### 1. Greeting Message

**Endpoint:** /user/
**Method:** GET
**Authentication:** HTTP Basic
**Response Status:** 200 OK
**Description:** Returns a greeting message.
**Response:**
```json
{
  "message": "Greetings!! Glad to see you here"
}
```
##### 2. Fetch User Profile

**Endpoint:** /user/profile
**Method:** GET
**Authentication:** HTTP Basic
**Response Status:** 200 OK
**Description:** Retrieves the profile information of the authenticated user.
**Response:**
```json
{
  "message": "User retrieved.",
  "data": {
    "id": 1,
    "firstName": "John",
    "lastName": "Doe",
    "email": "john.doe@example.com",
    "phone": "1234567890",
    "password": "encoded_password",
    "properties": []
  }
}
```
##### 3. Update User Profile

**Endpoint:** /user/update
**Method:** PUT
**Authentication:** HTTP Basic
**Response Status:** 202 Accepted
**Description:** Updates the authenticated user's profile.
**Request Body:**
```json
{
  "firstName": "John",
  "lastName": "Doe",
  "email": "john.doe@example.com",
  "password": "new_password",
  "phone": "1234567890"
}
```
**Response**
```json
{
  "message": "User details updated.",
  "data": {
    "id": 1,
    "firstName": "John",
    "lastName": "Doe",
    "email": "john.doe@example.com",
    "phone": "1234567890",
    "password": "encoded_password",
    "properties": []
  }
}
```
##### 4. Delete User Account

**Endpoint:** /user/delete
**Method:** DELETE
**Authentication:** HTTP Basic
**Response Status:** 202 Accepted
**Description:** Deletes the authenticated user account and associated properties.
**Response:**
```json
{
  "message": "User and associated properties removed."
}
```