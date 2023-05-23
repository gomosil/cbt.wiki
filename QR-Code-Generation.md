## API Endpoint

### Generate QR Code

```
GET /qr_code?lecture_id={lecture_id}&starting_time={starting_time}&duration={duration}
```

This endpoint generates a QR code for a specific lecture based on the provided lecture ID, starting time, and duration.

### Request Parameters

| Parameter       | Type   | Description                               |
|-----------------|--------|-------------------------------------------|
| lecture_id      | string | The ID of the lecture                      |
| starting_time   | string | The starting time of the attendence check  |
| duration        | string | The duration of the attendence check       |

### Response

The API will respond with the following HTTP status code and content type:

- `200 OK` with a response of type `image/png` representing the generated QR code.

### Example

**Request:**

```
GET /qr_code?lecture_id=123&starting_time=2023-05-23T09:00:00&duration=60
```

**Response:**

```
Status: 200 OK
Content-Type: image/png

[QR code image]
```

The response returns the generated QR code image for the specified lecture ID, starting time, and duration.
The QR code will be valid from starting time to the duration.