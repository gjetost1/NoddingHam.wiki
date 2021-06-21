## Dashboard
* GET `/api/dashboard`

## Securities
* GET `/api/securities/<ticker>`

## Portfolio
* GET `/api/portfolio/<int:userId>`
* PATCH `/api/portfolio/<int:userId>/<ticker>`
* POST `/api/portfolio/<int:userId>/<ticker>`
* DELETE `/api/portfolio/<int:userId>/<ticker>`

## Watchlist
* GET `/api/watchlist/<int:userId>`
* PATCH `/api/watchlist/<int:userId>/<ticker>`
* POST `/api/watchlist/<int:userId>/<ticker>`
* DELETE `/api/watchlist/<int:userId>/<ticker>`



