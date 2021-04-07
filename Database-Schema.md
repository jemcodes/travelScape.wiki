| column      | data type    | details               |
|-------------|--------------|-----------------------|
| id          | integer      | not null, primary key |
| pen_name    | varchar(20)  | not null, unique      |
| email       | varchar(50)  | not null, unique      |
| bio         | text         |                       |
| profile_pic | text         |                       |
| hashedPW    | varchar(255) | not null              |
| createdAt   | timestampz   | not null              |
| updatedAt   | timestampz   | not null              |