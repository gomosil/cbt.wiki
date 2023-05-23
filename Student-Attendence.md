## API Endpoint

### Lecture Attendance

```
POST /lecture_attend
```

This endpoint handles the attendance for a lecture.

### Request Parameters

The request requires the following parameters in the JSON body:

| Parameter   | Type   | Description               |
|-------------|--------|---------------------------|
| name        | string | The name of the student   |
| studentid   | string | The ID of the student     |

### Response

The API will respond with the following HTTP status codes:

- `200 OK` if the student's attendance is valid and the student is in the lecture student's list.
- `403 Forbidden` if the student's attendance is invalid or the student is not in the lecture student's list.

### Example

**Request:**

```json
POST /lecture_attend

{
  "name": "test",
  "studentid": "1234"
}
```

**Response:**

```
Status: 200 OK
```

The response indicates that the student's attendance is valid, and the student is in the lecture student's list.

**Request:**

```json
POST /lecture_attend

{
  "name": "invalid",
  "studentid": "5678"
}
```

**Response:**

```
Status: 403 Forbidden
```

The response indicates that the student's attendance is invalid, or the student is not in the lecture student's list.