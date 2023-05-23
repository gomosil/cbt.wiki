## API Endpoint

### Lecture Name

```
GET /lecture_name?lecture_id={lecture_id}
```

This endpoint retrieves the name of a specific lecture based on the provided lecture ID.

### Request Parameters

| Parameter     | Type   | Description            |
|---------------|--------|------------------------|
| lecture_id    | string | The ID of the lecture  |

### Response

The API will respond with the following HTTP status code and JSON response:

- `200 OK` with a JSON object containing the name of the lecture in the following format:

```json
{
  "name": "고급모바일실험"
}
```

The JSON response contains the following field:

| Field | Type   | Description               |
|-------|--------|---------------------------|
| name  | string | The name of the lecture    |

If the lecture ID provided is not found or invalid, the API will respond with:

- `404 Not Found` with an empty response body.

### Example

**Request:**

```
GET /lecture_name?lecture_id=123
```

**Response:**

```
Status: 200 OK
Content-Type: application/json

{
  "name": "고급모바일실험"
}
```

The response returns a JSON object with the name of the lecture based on the provided lecture ID.

**Request:**

```
GET /lecture_name?lecture_id=invalid
```

**Response:**

```
Status: 404 Not Found
```

The response indicates that the lecture ID provided is not found or invalid.