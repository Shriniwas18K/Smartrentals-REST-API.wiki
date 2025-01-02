
## Authentication

The API uses HTTP Basic stateless authentication. Only authenticated users can create, update, and delete property listings. Unauthenticated users can retrieve property listings, contact property owners, and access the public routes.
For accessing non-public endpoints each request should contain *base64 encoded credentials (username and password)* in authorization header and user should be registered to the platform.

## Entities

### Property

The `Property` entity represents a property listing with various attributes, including address, user, area, rent, type, and base64-encoded images.

#### Attributes

- **id**: Unique identifier for the property.
- **address**: Address of the property.
- **user**: Reference to the user who owns the property.
- **area**: Area of the property in square feet.
- **rent**: Rent amount for the property.
- **type**: Type of the property (ONE_BHK,TWO_BHK,THREE_BHK,BUNGALOW,ONE_RK).
- **base64EncodedImages**: List of base64-encoded images of the property.

### User

The `User` entity represents a user with various attributes, including first name, last name, phone, email, and a list of properties they own.

#### Attributes

- **id**: Unique identifier for the user.
- **firstName**: First name of the user.
- **lastName**: Last name of the user.
- **phone**: Phone number of the user.
- **email**: Email address of the user (used as username in Spring Security).
- **password**: Encrypted password of the user.
- **properties**: List of properties owned by the user.
