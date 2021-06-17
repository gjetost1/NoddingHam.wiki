
## `users`

| column name    | data type     | details                   |
|----------------|---------------|---------------------------|
| id             | integer       | not null, primary key     |
| username       | string(4,30)  | not null, unique          |
| email          | string(3, 256)| not null, unique          |
| hashedPassword | string        | not null                  |
| created_at     | datetime      | not null                  |
| updated_at     | datetime      | not null                  |


## `users_securities`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| userId        | integer   | not null, foreign key |
| securityId    | integer   | not null, foreign key |

* `usersId` references `users` table
* `securitiesId` references `securities` table


## `securities`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| ticker        | dateonly  | not null              |
| type          | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |
