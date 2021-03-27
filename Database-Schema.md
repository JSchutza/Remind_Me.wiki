# Users
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | int.          | not null, primary key |
| username       | varchar(45)   | not null              |
| email          | email(100)    | not null, unique      |
| hashedPassword | varbinary(255)| not null              |

