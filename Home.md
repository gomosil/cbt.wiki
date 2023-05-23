## Backend APIs
REST API is used for serving requests from frontend in backend service. The following endponints are the list of all supported APIs.

### Professor Related
- [`/login`](https://github.com/gomosil/cbt/wiki/Login-API): Login API for professors.
- [`/professor_info`](https://github.com/gomosil/cbt/wiki/Professor-Information): Retrieve all lectures and name for the professor.
- [`/lecture_list`](https://github.com/gomosil/cbt/wiki/Professor-Lecture-List): Retrieve all lecture information for a professor.

### Lecture Related
- [`/lecture_name`](https://github.com/gomosil/cbt/wiki/Lecture-Name-from-ID): Get lecture's string name from lecture id.
- [`/lecture_details`](https://github.com/gomosil/cbt/wiki/Lecture-Student-List): Get list of students in lecture.

### Attendence Related
- [`/qr_code`](https://github.com/gomosil/cbt/wiki/QR-Code-Generation): Generates QR code for mid attendence.
- [`/stop_attendence`](https://github.com/gomosil/cbt/wiki/Mid-Attendence-Expire): Expire mid-attendence immediately.
- [`/attendance_extend`](https://github.com/gomosil/cbt/wiki/Mid-Attendence-Extend): Extend mid-attendence for a duration.

### API for Students
- [`/attendance_extend`](https://github.com/gomosil/cbt/wiki/Mid-Attendence-Extend): Attend the mid attendence for students.