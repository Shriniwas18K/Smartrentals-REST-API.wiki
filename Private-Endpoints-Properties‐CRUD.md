
#### Properties-CRUD

##### 1. Create a New Property

**URL:** /property/new
**Method:** POST
**Authentication:** HTTP Basic
**Consumes:** application/json
**Request Body:**
```json
{
  "address": "456 Elm Street, Springfield, Somewhere",
  "area": 950,
  "rent": 1200,
  "type": "TWO_BHK",
  "base64EncodedImages": [
    "iVBORw0KGgoAAAANSUhEUgAAAoAAAAHgCAIAAAD7E5cJAAAABmJLR0QA/wD/AP+gvaeT...",
    // NOTE : it is responsiblity of user to provide the base64 encoded images,
    // the rest api doesnt check wheter encoding is valid, the given images are
    // stored as it is.
  ]
}
```
**Response:**
**Status:** 201 Created
**Body:**
```json
{
  "message": "Property Listed.",
  "data": {
    "id": 1,
    "address": "456 Elm Street, Springfield, Somewhere",
    "area": 950,
    "rent": 1200,
    "type": "TWO_BHK",
    "base64EncodedImages": [
      "iVBORw0KGgoAAAANSUhEUgAAAoAAAAHgCAIAAAD7E5cJAAAABmJLR0QA/wD/AP+gvaeT..."
    ]
  }
}
```
##### 2. Get All Properties of the Logged-in User

**URL:** /property/user
**Method:** GET
**Authentication:** HTTP Basic
**Response:**
**Status:** 200 OK
**Body:**
```json
{
  "message": "Properties retrieved.",
  "count": 2,
  "data": [
    {
      "id": 1,
      "address": "456 Elm Street, Springfield, Somewhere",
      "area": 950,
      "rent": 1200,
      "type": "TWO_BHK",
      "base64EncodedImages": [
        "iVBORw0KGgoAAAANSUhEUgAAAoAAAAHgCAIAAAD7E5cJAAAABmJLR0QA/wD/AP+gvaeT..."
      ]
    },
    {
      "id": 2,
      "address": "123 Main St, Springfield",
      "area": 1200,
      "rent": 1500,
      "type": "THREE_BHK",
      "base64EncodedImages": [
        "iVBORw0KGgoAAAANSUhEUgAAAoAAAAHgCAIAAAD7E5cJAAAABmJLR0QA/wD/AP+gvaeT..."
      ]
    }
  ]
}
```
##### 3. Get a Property by ID

**URL:** /property/{id}
**Method:** GET
**Authentication:** HTTP Basic
**Response:**
**Status:** 200 OK or 404 Not Found
**Body:**
```json
{
  "message": "Property Retrieved.",
  "data": {
    "id": 1,
    "address": "456 Elm Street, Springfield, Somewhere",
    "area": 950,
    "rent": 1200,
    "type": "TWO_BHK",
    "base64EncodedImages": [
      "iVBORw0KGgoAAAANSUhEUgAAAoAAAAHgCAIAAAD7E5cJAAAABmJLR0QA/wD/AP+gvaeT..."
    ]
  }
}
```
##### 4. Update a Property

**URL:** /property/{id}
**Method:** PUT
**Authentication:** HTTP Basic
**Consumes:** application/json
**Request Body:**
```json
{
  "address": "789 Oak Street, Springfield",
  "area": 1000,
  "rent": 1300,
  "type": "TWO_BHK",
  "base64EncodedImages": [
    "iVBORw0KGgoAAAANSUhEUgAAAoAAAAHgCAIAAAD7E5cJAAAABmJLR0QA/wD/AP+gvaeT..."
  ]
}
```
**Response:**
**Status:** 200 OK or 404 Not Found
**Body:**
```json
{
  "message": "Property Updated.",
  "data": {
    "id": 1,
    "address": "789 Oak Street, Springfield",
    "area": 1000,
    "rent": 1300,
    "type": "TWO_BHK",
    "base64EncodedImages": [
      "iVBORw0KGgoAAAANSUhEUgAAAoAAAAHgCAIAAAD7E5cJAAAABmJLR0QA/wD/AP+gvaeT..."
    ]
  }
}
```
##### 5. Delete a Property

**URL:** /property/{id}
**Method:** DELETE
**Authentication:** HTTP Basic
**Response:**
**Status:** 200 OK or 404 Not Found
**Body:**
```json
{
  "message": "Property Deleted."
}
```
