## API Endpoint

### Stop Attendance

```
POST /stop_attendance
```

This endpoint stops the attendance for a specific lecture immediately.

### Request Parameters

The request requires the following parameters in the JSON body:

| Parameter   | Type   | Description                              |
|-------------|--------|------------------------------------------|
| lecture_id  | string | The ID of the lecture to stop attendance  |
| password    | string | The password of the professor             |

### Response

The API will respond with the following HTTP status codes:

- `200 OK` if the attendance was successfully stopped and the QR code expired.
- `403 Forbidden` if the professor's password is invalid.
- Other standard HTTP response codes for invalid requests or server errors.

### Example

**Request:**

```json
POST /stop_attendance

{
  "lecture_id": "123456",
  "password": "secretpassword"
}
```

**Response:**

```
Status: 200 OK
```

The response indicates that the attendance for the specified lecture was successfully stopped, and the QR code expired.

**Request:**

```json
POST /stop_attendance

{
  "lecture_id": "123456",
  "password": "invalidpassword"
}
```

**Response:**

```
Status: 403 Forbidden
```

The response indicates that the professor's password is invalid.