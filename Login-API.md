## API Endpoint

### Login

```
POST /login
```

This endpoint handles user login.

### Request Body

The request body should be in JSON format and contain the following fields:

| Field     | Type   | Description            |
|-----------|--------|------------------------|
| id        | string | The professor's ID     |
| password  | string | The professor's password |

### Response

The API will respond with the following HTTP status codes:

- `200 OK` if the credentials provided are correct.
- `403 Forbidden` if the credentials provided are incorrect.

### Example

**Request:**

```
POST /login
Content-Type: application/json

{
  "id": "test",
  "password": "1234"
}
```

**Response:**

```
Status: 200 OK
```

or

```
Status: 403 Forbidden
```

The `200 OK` response indicates that the login credentials provided (`id` and `password`) were correct. The `403 Forbidden` response indicates that the provided credentials were incorrect.

> This does not use SHA256 or any other security methods, therefore this shall have improvements with security in the future