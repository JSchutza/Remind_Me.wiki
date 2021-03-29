-----------------------------------------------------------

# Users
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | int.          | not null, primary key |
| user_name      | varchar(45)   | not null              |
| email          | email(100)    | not null, unique      |
| hased_password | varbinary(255)| not null              |




-----------------------------------------------------------



# Notebooks
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | int.          | not null, primary key |
| name           | varchar(100)  | not null              |
| description    | varchar(255)  | allowNull: true       |
| notebook_owner | int           | not null, FK          |


-----------------------------------------------------------


# Notes
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | int.          | not null, primary key |
| due_date| varchar(45)   | not null              |
| title| email(100)    | not null, unique      |
| content| varbinary(255)| not null              |
notebook_id

-----------------------------------------------------------


# Tags
| column name    | data type     | details               |
|----------------|---------------|-----------------------|
| id             | int.          | not null, primary key |
| name| varchar(45)   | not null              |
| creator_id| email(100)    | not null, unique      |
| note_id| varbinary(255)| not null              |


-----------------------------------------------------------