# Schema Information

### user
column name | data type | details
| --------- | --------- | ------ |
id | integer | not null, primary key
username | string | not null, indexed, unique
email | string | not null, indexed, unique
img_url | string | not null
password_digest | string | not null
session_token | string | not null, indexed, unique
created_at | datetime | not null
updated_at | datetime | not null

### shelf
column name | data type |  details
| --------- | --------- | ------- | 
id | integer | not null, primary key
name | string | not null
user_id | integer | not null, indexed, foreign key
shelving_id | integer | not null, indexed, foreign key

### book
column name | data type | details
| --------- | --------- | ------ |
id | integer | not null, primary key
title | string | not null
author | string | not null
shelving_id | integer | indexed, foreign key
status | boolean | not null
img_url | string | not null

### shelving
column name | data type | details
| ----------| --------- | ------- |
id | integer | primary key
book_id | integer | not null, foreign key
shelf_id | integer | not null, foreign key

### reviews
column name | data type | details
| --------- | --------- | ------ | 
id | integer | not null, primary key
title | string | not null
body | string | not null
created_at | datetime | not null
updated_at | datetime | not null
user_id | integer | not null, indexed, foreign key
book_id | integer | not null, indexed, foreign key

note: not sure how ratings are supposed to come in