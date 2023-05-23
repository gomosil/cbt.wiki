Certainly! Here's the updated documentation for the API endpoint that includes the request parameter:

## API Endpoint

### Professor Information

```
GET /professor_info?id={professor_id}
```

This endpoint retrieves professor information based on the provided professor ID.

### Request Parameters

| Parameter     | Type   | Description            |
|---------------|--------|------------------------|
| id            | string | The professor's ID     |

### Response

The API will respond with the following HTTP status codes and JSON response:

- `200 OK` with a JSON object containing professor information in the following format:

```json
{
  "name": "정우진",
  "lectures": [
    "고급모바일실험",
    "운영체제",
    "컴퓨터구조"
  ]
}
```

The JSON response contains the following fields:

| Field     | Type     | Description                |
|-----------|----------|----------------------------|
| name      | string   | The professor's name       |
| lectures  | string[] | List of lectures taught by the professor |

If the professor ID provided is not found or invalid, the API will respond with:

- `404 Not Found` with an empty response body.

### Example

**Request:**

```
GET /professor_info?id=test
```

**Response:**

```
Status: 200 OK
Content-Type: application/json

{
  "name": "정우진",
  "lectures": [
    "고급모바일실험",
    "운영체제",
    "컴퓨터구조"
  ]
}
```

The response returns a JSON object with the professor's name and a list of lectures taught by the professor based on the provided professor ID.

**Request:**

```
GET /professor_info?id=invalid
```

**Response:**

```
Status: 404 Not Found
```

The response indicates that the professor ID provided is not found or invalid.