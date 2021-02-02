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

### API Routes Used

- [`GET /api/restaurants/:city/`](./API-Documentation#retrieve-all-restaurants-of-a-single-city)

## `/restaurants/:id`

Restaurants Page


### API Routes Used

- [`GET /api/restaurants/:id/`](./API-Documentation#retrieve-a-single-restaurant)

## `/restaurants/:id`



### API Routes Used

- [`GET /api/restaurants/:id`](./API-Documentation#retrieve-a-single-group)

## `/create-review`

Navigation bar, Create Review form

### API Routes Used

- [`POST /api/reviews/create]

## `/events/:id`

Navigation bar, details for specified event, Event Edit form, Event
Delete button, RSVP button, Comments Section, Add/Edit Comment Field

### API Routes Used

- [`GET /api/events/:id`](./API-Documentation#retrieve-a-single-event)
- [`DELETE /api/events/:id`](./API-Documentation#delete-an-event)
- [`PUT /api/events/:id`](./API-Documentation#edit-an-event)
- [`POST /api/events/:id/rsvps`](./API-Documentation#rsvp-for-an-event)
- [`DELETE /api/events/:id/rsvps`](./API-Documentation#remove-rsvp-for-an-event)
- [`POST /api/events/:id/comments`](./API-Documentation#comment-on-an-event)
- [`DELETE /api/events/:id/comments`](./API-Documentation#remove-comment-for-an-event)
- [`PUT /api/events/:id/comments`](./API-Documentation#edit-comment-for-an-event)

## `/create-event`

Navigation bar, Create Event form

### API Routes Used

- [`POST /api/groups/create]