## Dashboard
* GET `/api/dashboard`

## Individual Securities
* GET `/api/securities/<ticker>`

## Portfolio
* GET `/api/users/<int:userId>/portfolio`
* PATCH `/api/users/<int:userId>/portfolio/<ticker>`
* POST `/api/users/<int:userId>/portfolio/<ticker>`
* DELETE `/api/users/<int:userId>/portfolio/<ticker>`

## Watchlist
* GET `/api/users/<int:userId>/watchlist`
* PATCH `/api/users/<int:userId>/watchlist/<ticker>`
* POST `/api/users/<int:userId>/watchlist/<ticker>`
* DELETE `/api/users/<int:userId>/watchlist/<ticker>`
