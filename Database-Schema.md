
![NoddingHam DB](https://user-images.githubusercontent.com/73906585/122485024-957fe700-cf9b-11eb-81d3-5f463ed14c68.png)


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
| relation      | string    | not null              |
| userId        | integer   | not null, foreign key |
| securityId    | integer   | not null, foreign key |

* `relation` value can be "portfolio" or "watchlist"
* `userId` references `users` table
* `securityId` references `securities` table


## `securities`

| column name   | data type | details               |
|---------------|-----------|-----------------------|
| id            | integer   | not null, primary key |
| ticker        | string    | not null              |
| type          | integer   | not null, foreign key |
| created_at    | datetime  | not null              |
| updated_at    | datetime  | not null              |

