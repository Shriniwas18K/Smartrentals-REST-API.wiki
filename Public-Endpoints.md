
##### 1. User Registration

**Endpoint:** `POST /registration`  
**Description:** Register a new user.  
**Request Body:**
```json
{
  "firstName": "John",
  "lastName": "Doe",
  "phone": "1234567890",
  "email": "johndoe@example.com",
  "password": "password123"
}
```
**Response Body:**
```json
{
  "message": "Registration Successful.",
  "data": {
    "id": 1,
    "firstName": "John",
    "lastName": "Doe",
    "phone": "1234567890",
    "email": "johndoe@example.com"
  }
}
```
##### 2. Search Properties

**Endpoint:** GET /search 
**Description:** Search for properties based on criteria.
**Request Query Parameters:**

    - address (optional): Search by address.

    - type (optional): Search by property type (ONE_BHK,TWO_BHK,THREE_BHK,BUNGALOW,ONE_RK).

    - minRent (optional): Minimum rent amount.

    - maxRent (optional): Maximum rent amount.

**Response:**
```json
{
  "message": "Properties Retrieved.",
  "data": [
    {
      "id": 1,
      "address": "123 Main St, Springfield",
      "area": 1200,
      "rent": 1500,
      "type": "THREE_BHK",
      "base64EncodedImages": [
        "iVBORw0KGgoAAAANSUhEUgAAAoAAAAHgCAIAAAD7E5cJAAAABmJLR0QA/wD/AP+gvaeT..."
      ]
    },
    {
      "id": 2,
      "address": "456 Elm St, Springfield",
      "area": 900,
      "rent": 1000,
      "type": "TWO_BHK",
      "base64EncodedImages": [
        "iVBORw0KGgoAAAANSUhEUgAAAoAAAAHgCAIAAAD7E5cJAAAABmJLR0QA/wD/AP+gvaeT..."
      ]
    }
  ]
}
```
##### 3. Greetings
**Endpoint:** GET /
**Response Status:** 200 OK
**Response Body**
```json
{
    "message":"Greetings!! Have look at our docs https://github.com/Shriniwas18K/properties-crud/tree/main?tab=readme-ov-file#property-crud-operations-api"
}
```
