## API Endpoint

### Lecture List

```
GET /lecture_list?id={professor_id}
```

This endpoint retrieves the list of lectures for a specific professor based on the provided professor ID.

### Request Parameters

| Parameter     | Type   | Description            |
|---------------|--------|------------------------|
| id            | string | The professor's ID     |

### Response

The API will respond with the following HTTP status code and JSON response:

- `200 OK` with a JSON array containing the list of lectures in the following format:

```json
[
  {
    "name": "고급모바일실험",
    "dept": "모바일시스템공학과",
    "lectured": false,
    "count": 11,
    "id": 1
  },
  {
    "name": "운영체제",
    "dept": "모바일시스템공학과",
    "lectured": false,
    "count": 12,
    "id": 2
  }
]
```

Each lecture object in the JSON response contains the following fields:

| Field     | Type    | Description                                |
|-----------|---------|--------------------------------------------|
| name      | string  | The name of the lecture                     |
| dept      | string  | The department offering the lecture          |
| lectured  | boolean | Indicates if the lecture has been conducted |
| count     | integer | The number of students enrolled in the lecture |
| id        | integer | The identifier of the lecture                |

If the professor ID provided is not found or invalid, the API will respond with:

- `404 Not Found` with an empty response body.

### Example

**Request:**

```
GET /lecture_list?id=test
```

**Response:**

```
Status: 200 OK
Content-Type: application/json

[
  {
    "name": "고급모바일실험",
    "dept": "모바일시스템공학과",
    "lectured": false,
    "count": 11,
    "id": 1
  },
  {
    "name": "운영체제",
    "dept": "모바일시스템공학과",
    "lectured": false,
    "count": 12,
    "id": 2
  }
]
```

The response returns a JSON array with lecture objects, representing the list of lectures taught by the professor with the provided professor ID.

**Request:**

```
GET /lecture_list?id=invalid
```

**Response:**

```
Status: 404 Not Found
```

The response indicates that the professor ID provided is not found or invalid.