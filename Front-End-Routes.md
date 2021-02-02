# User Routes

## `/start`

Log In Page

### API Routes Used

- [`POST /api/auth/login`](./API-Documentation#log-in)

## `/start`

Sign Up Page

### API Routes Used

- [`POST /api/auth/signup`](./API-Documentation#sign-up)

## `/`

Home Page

Authentication not required to access

Navigation bar, search bar (future feature), landing page

## `/restaurants/:city`

City Page

Authentication not required to access

Navigation bar, search bar (future feature), city page, restaurant cards from city, map, community impact

### API Routes Used

- [`GET /api/restaurants/:city/`](./API-Documentation#retrieve-all-restaurants-of-a-single-city)

## `/restaurants/:id`

Restaurants Page

Authentication not required to access

Navigation bar, search bar (future feature), restaurants page, review feed, links(call, order, directions, add review), overall score, address

### API Routes Used

- [`GET /api/restaurants/:id/`](./API-Documentation#retrieve-a-single-restaurant)

### API Routes Used

- [`GET /api/restaurants/:id`](./API-Documentation#retrieve-a-single-group)

## `/create-review`

Review Form Page

Navigation bar, Create Review Form

### API Routes Used

- [`POST /api/reviews/create]

## `/restaurants/:id/reviews`

Navigation bar, details for restaurant, create/edit/delete review option, reviews section

### API Routes Used

- [`GET /api/reviews/:id`](./API-Documentation#retrieve-a-single-review)
- [`DELETE /api/reviews/:id`](./API-Documentation#delete-a-review)
- [`PUT /api/reviews/:id`](./API-Documentation#edit-a-review)
- [`POST /api/reviews`](./API-Documentation#create-a-review)
