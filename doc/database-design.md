# CampusFix – Database Design

## 1. Complaints Table

| Field | Purpose | Example |
|---|---|---|
| complaint_id | Unique complaint ID | 101 |
| title | Short issue description | Projector not working |
| description | Detailed issue description | Projector in Room 204 is not working |
| category | Type of complaint | Equipment |
| location | Issue location | Room 204 |
| priority | Complaint importance | High |
| status | Current complaint status | Open |
| created_at | Submission date and time | Automatically recorded |
| student_id | Student who submitted it | 25 |
| assigned_staff_id | Staff member handling it | 8 |

## 2. Complaint Attachments Table

| Field | Purpose | Example |
|---|---|---|
| attachment_id | Unique image ID | 1 |
| complaint_id | Complaint linked to the image | 101 |
| file_name | Original image name | projector.jpg |
| file_path | Stored image location | uploads/projector.jpg |
| uploaded_at | Upload date and time | Automatically recorded |

## 3. Priority Levels

- Low – Minor issue that can wait.
- Medium – Issue that should be addressed soon.
- High – Issue affecting regular campus activities.
- Critical – Serious issue requiring immediate attention.

## 4. Image Attachment Rules

- Students can attach multiple images to one complaint.
- Only JPEG and PNG images are allowed.
- File size will be limited.
- Image files will be stored separately from the MySQL database.
- MySQL will store their file names and paths.