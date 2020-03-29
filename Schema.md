# Database Schema

### users
| column name  | data type     | validations |
| ------------ | ------------- | ------------|
| id           | integer       | primary key |         
| username     | string        | not null, unique, indexed |
| email        | string        | not null, unique |
| password_digest | string        | not null      |
| session_token   | string        | not null, unique |
| created_at | datetime | |
| updated_at | datetime | |
***
### songs
| column name  | data type     | validations |
| ------------ | ------------- | ------------|
| id           | integer       | primary key |         
| title     | string        | not null |
| artist_name       | string        | not null|
| artist_id | string        | not null, foreign_key, indexed      |
| created_at | datetime | |
| updated_at | datetime | |
***
### artists
| column name  | data type     | validations |
| ------------ | ------------- | ------------|
| id           | integer       | primary key |         
| name     | string        | not null |
| created_at | datetime | |
| updated_at | datetime | |
***
### likes
| column name  | data type     | validations |
| ------------ | ------------- | ------------|
| id           | integer       | primary key |         
| user_id     | integer        | not null, foreign_key, indexed |
| song_id        | integer      | not null, foreign_key, indexed |
| created_at | datetime | |
| updated_at | datetime | |
***
### reposts
| column name  | data type     | validations |
| ------------ | ------------- | ------------|
| id           | integer       | primary key |         
| user_id     | integer        | not null, foreign_key, indexed |
| song_id        | integer      | not null, foreign_key, indexed |
| created_at | datetime | |
| updated_at | datetime | |