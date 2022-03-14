![Capture](https://user-images.githubusercontent.com/88405940/158276169-ad97726c-c5f9-48d9-b18b-0c724671802a.PNG)
## `users`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  |not null, primary key  |
| username  | string  | not null |
| email  | string | not null, unique |
| hashedPassword | string | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

## `birds`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  |not null, primary key  |
| common_name | string | not null |
| scientific_name | string | not null |
| family | string | not null |
| description | text | not null |
| sounds | string | not null |
| image | string | not null |
| range | string | not null |
| conservation_status | string | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

## `sightings`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  |not null, primary key  |
| user_id | integer | not null, foreign key |
| bird_id | integer | not null |
| address | string | not null |
| details | text | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |

## `comments`
| column name  | data type | details |
| ------------- | ------------- | ------------- |
| id  | integer  |not null, primary key  |
| user_id | integer | not null, foreign key |
| sighting_id | integer | not null |
| body | text | not null |
| created_at | timestamp | not null |
| updated_at | timestamp | not null |