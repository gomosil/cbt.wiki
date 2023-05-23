## API Endpoint

### Attendance Extension

```
POST /attendance_extend
```

This endpoint extends the attendance duration for a specific lecture.

### Request Parameters

The request requires the following parameters in the JSON body:

| Parameter   | Type   | Description                                     |
|-------------|--------|-------------------------------------------------|
| lecture_id  | string | The ID of the lecture to extend attendance       |
| password    | string | The password of the professor                    |
| duration    | int    | The duration in minutes to extend attendance     |

### Response

The API will respond with the following HTTP status codes:

- `200 OK` if the attendance duration was successfully extended.
- `403 Forbidden` if the professor's password is invalid.
- Other standard HTTP response codes for invalid requests or server errors.

### Example

**Request:**

```json
POST /attendance_extend

{
  "lecture_id": "123456",
  "password": "secretpassword",
  "duration": 15
}
```

**Response:**

```
Status: 200 OK
```

The response indicates that the attendance duration for the specified lecture was successfully extended.

**Request:**

```json
POST /attendance_extend

{
  "lecture_id": "123456",
  "password": "invalidpassword",
  "duration": 15
}
```

**Response:**

```
Status: 403 Forbidden
```

The response indicates that the professor's password is invalid.