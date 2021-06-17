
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
| typeId        | integer   | not null, foreign key |
| userId        | integer   | not null, foreign key |
| securityId    | integer   | not null, foreign key |

* `typeId` references `types` table
* `userId` references `users` table
* `securityId` references `securities` table


## `securities`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| ticker        | dateonly  | not null              |
| type          | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |


## `types`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| type          | dateonly  | not null              |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

*types are 'portfolio' and 'watchlist'