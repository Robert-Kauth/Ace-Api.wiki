# Database Schema

## Users

| **column name**     | **data type** | **details**               |
|-----------------|-----------|-----------------------|
| id              | integer   | not null, primary key |
| full_name       | string    | not null              |
| user_name       | string    | not null, unique      |
| email           | string    | not null, unique      |
| hashed_password | string    | not null              |