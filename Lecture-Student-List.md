## API Endpoint

### Lecture Details

```
GET /lecture_details?lecture_id={lecture_id}
```

This endpoint retrieves the details of a specific lecture based on the provided lecture ID.

### Request Parameters

| Parameter     | Type   | Description            |
|---------------|--------|------------------------|
| lecture_id    | string | The ID of the lecture  |

### Response

The API will respond with the following HTTP status code and JSON response:

- `200 OK` with a JSON array containing the details of the lecture in the following format:

```json
[
  {
    "student_name": "강형철",
    "student_id": "32####03",
    "department": "모바일시스템공학과",
    "attendance": 1
  },
  {
    "student_name": "김민주",
    "student_id": "32####71",
    "department": "모바일시스템공학과",
    "attendance": 1
  },
  ...
]
```

Each object in the JSON response represents a student's details for the lecture and contains the following fields:

| Field         | Type    | Description                              |
|---------------|---------|------------------------------------------|
| student_name  | string  | The name of the student                   |
| student_id    | string  | The ID of the student                     |
| department    | string  | The department of the student             |
| attendance    | integer | The attendance status for the lecture (0: absent, 1: present) |

If the lecture ID provided is not found or invalid, the API will respond with:

- `404 Not Found` with an empty response body.

### Example

**Request:**

```
GET /lecture_details?lecture_id=1
```

**Response:**

```
Status: 200 OK
Content-Type: application/json

[
  {
    "student_name": "강형철",
    "student_id": "32####03",
    "department": "모바일시스템공학과",
    "attendance": 1
  },
  {
    "student_name": "김민주",
    "student_id": "32####71",
    "department": "모바일시스템공학과",
    "attendance": 1
  },
  ...
]
```

The response returns a JSON array with objects representing the details of the students for the lecture with the provided lecture ID.

**Request:**

```
GET /lecture_details?lecture_id=invalid
```

**Response:**

```
Status: 404 Not Found
```

The response indicates that the lecture ID provided is not found or invalid.