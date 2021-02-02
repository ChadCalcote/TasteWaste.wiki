The TasteWaste API is organized around REST. The API has predictable resource
oriented URLs, accepts JSON-encoded request bodies, returns JSON-encoded
responses, and uses standard HTTP response codes and verbs.

API routes are not user-facing and should only be used by developers.

Resources:

- [Users](#users)
- [Restaurants](#restaurants)
- [Reviews](#reviews)

---

## Users

Endpoints for the `Users` resource:

- [Log In](#log-in) - `POST /api/auth/login`
- [Sign Up](#sign-up) - `POST /api/auth/signup`
- [Log Out](#log-out) - `GET /api/auth/logout`
- [Authenticate](#authenticate) - `GET /api/auth`
- [Unauthorized](#unauthorized) - `GET /api/auth/unauthorized`
- [Retrieve All Users](#retrieve-all-users) - `GET /api/users`
- [Retrieve Single User](#retrieve-single-user) - `GET /api/users/<int:id>`
- [Retrieve User Reviews](#retrieve-user-reviews) - `GET /api/users/<int:id/reviews>`

---

### Log In

_Logs an existing user into the application_

#### `POST /api/auth/login`

#### Body Parameters

| Parameter    | Type     | Description                                  | Notes    |
| :----------- | :------- | :------------------------------------------- | :------- |
| `username`      | `string` | `username` of the user logging in               | required |
| `password`   | `string` | `password` of the user logging in            | required |

#### Returns

Returns a [current user object](#current-user-object) if successful and sets an
HTTP-only auth cookie, and returns an [errors object](#errors-object) otherwise.

---

### Sign Up

_Creates a new user and logs them into the application_

#### `POST /api/auth/signup`

#### Body Parameters

| Parameter         | Type     | Description                         | Notes                        |
| :---------------- | :------- | :---------------------------------- | :--------------------------- |
| `username`        | `string40` | Desired `username` of the new user  | required, unique                     |
| `email`           | `string` | Desired `email` of the new user     | required, unique                    |
| `photo`           | `string` | Desired `photo` of the new user     | required                   |
| `zip_code`        | `string` | Desired `zip_code` of the new user  | required                     |
| `password`        | `string` | Url path to desired image of the new user  | required                     |


#### Returns

Returns a [current user object](#current-user-object) if successful and sets an
HTTP-only auth cookie, and returns an [errors object](#errors-object) otherwise.

---

### Log Out

_Logs out the current user_

#### `GET /api/auth/logout`

#### Returns

Returns a [logged out](#logged-out-message) message.

---

### Authenticate

_Authenticates a user_

#### `GET /api/auth/`

#### Path Parameters

| Parameter | Type | Description      | Notes    |
| :-------- | :--- | :--------------- | :------- |
| `id`      | `ID` | `id` of the user | required |


#### Returns

Returns a [current user object](#current-user-object) if successful, and returns an [errors object](#errors-object)
otherwise.

---

### Unauthorized

_Returns unauthorized JSON when flask-login authentication fails_

#### `GET /api/auth/unauthorized`

#### Returns

Returns an [errors object](#errors-object).

---

### Retrieve All Users

_Returns all users stored in the database._

#### `GET /api/users`

#### Returns

Returns an array of [user object](#user-object)s.

---

### Retrieve Single User

_Returns user specified by id provided in URL_

#### `GET /api/users/:id`

#### Path Parameters

| Parameter | Type | Description      | Notes    |
| :-------- | :--- | :--------------- | :------- |
| `id`      | `ID` | `id` of the user | required |

#### Returns

Returns a [user object](#user-object).


---

### Retrieve User Reviews

_Returns reviews specified by user id provided in URL_

#### `GET /api/users/:id/reviews`

#### Path Parameters

| Parameter | Type | Description      | Notes    |
| :-------- | :--- | :--------------- | :------- |
| `id`      | `ID` | `id` of the user | required |

#### Returns

Returns an array of [group object](#group-object)s.

---

## Restaurants

Endpoints for the `Restaurants` resource:

- [Retrieve All Restaurants](#retrieve-all-restaurants) - `GET /api/restaurants`
- [Retrieve a Single Restaurant](#retrieve-a-single-restaurant) - `GET /api/restaurants/:id`
- [Retrieve all reviews for a Single Restaurant](#retrieve-all-reviews-for-a-single-restaurant) - `GET /api/restaurants/:id/reviews`
- [Retrieve all restaurants of a Single City](#retrieve-all-restaurants-of-a-single-city) - `GET /api/restaurants/:city`

---

### Retrieve All Restaurants

_Retrieves all the restaurants_

#### `GET /api/restaurants`

#### Returns

Returns an array of [restaurant object](#restaurant-object)s if successful, and returns
an [errors object](#errors-object) otherwise

---

### Retrieve a Single Restaurant

_Retrieves a single restaurant with the specified id_

#### `GET /api/restaurants/:id`

#### Path Parameters

| Parameter | Type | Description                   | Notes    |
| :-------- | :--- | :---------------------------- | :------- |
| `id`      | `ID` | `id` of the restuarant to retrieve | required |

#### Returns

Returns a [restaurant object](#restaurant-object) if successful, and returns an [errors object](#errors-object) otherwise.

---

### Retrieve all Reviews for a Single Restaurant

_Retrieves an array of all Reviews associated with a Restaurant with the specified id_

#### `GET /api/restaurants/:id/reviews`

#### Path Parameters

| Parameter | Type | Description                   | Notes    |
| :-------- | :--- | :---------------------------- | :------- |
| `id`      | `ID` | `id` of the restaurant to retrieve | required |

#### Returns

Returns an array of [review object](#review-object)s if successful, and returns
an [errors object](#errors-object) otherwise

---

### Retrieve all Restaurants of a Single City

_Retrieves a user object with the user who owns the group with the specified id_

#### `GET /api/restaurants/:city`

#### Path Parameters

| Parameter | Type | Description                   | Notes    |
| :-------- | :--- | :---------------------------- | :------- |
| `city`      | `string` | `city` of the restaurant to retrieve | required |

#### Returns

Returns an array of [restaurant object](#restaurant-object)s if successful, and returns
an [errors object](#errors-object) otherwise

---

## Reviews

Endpoints for the `Reviews` resource:

- `Reviews`
  - [Retrieve All Reviews](#retrieve-all-reviews) - `GET /api/reviews`
  - [Retrieve a Single Review](#retrieve-a-single-review) - `GET /api/reviews/:id`
  - [Create a Review](#create-a-review) - `POST /api/reviews`
  - [Edit a Review](#edit-a-review) - `PUT /api/reviews/:id`
  - [Delete a Review](#delete-a-review) - `DELETE /api/reviews/:id`

---

### Retrieve All Reviews

_Retrieves all the reviews_

#### `GET /api/reviews`

#### Returns

Returns an array of [review object](#review-object)s if successful, and returns an [errors object](#errors-object) otherwise

---

### Retrieve a Single Review

_Retrieves a single Review with the specified id_

#### `GET /api/reviews/:id`

#### Path Parameters

| Parameter | Type | Description                   | Notes    |
| :-------- | :--- | :---------------------------- | :------- |
| `id`      | `ID` | `id` of the review to retrieve | required |

#### Returns

Returns an [review object](#review-object) if successful, and returns an [errors object](#errors-object) otherwise.

---

### Create a Review

_Create a new review_

#### `POST /api/reviews`

#### Body Parameters

| Parameter        |        Type        | Description                               | Notes    |
| :--------        | :----------------: | :---------------------------------------- | :------- |
| `user_id`     |     `integer`       | `user_id` of the review being created   | required |
| `restaurant_id`    |     `integer`         | `restaurant` of the review being created  | required |
| `body`       |     `text`       | `body` of the review being created     | required |
| `rating`       |     `integer`       | `rating` of the review being created     | required |
| `bags`      | `boolean` | `bags` of the review being created | required |
| `utensils`      | `boolean` | `utensils` of the review being created | required |
| `napkins`      | `boolean` | `napkins` of the review being created | required |
| `cups`      | `boolean` | `cups` of the review being created | required |
| `bowls`      | `boolean` | `bowls` of the review being created | required |
| `straws`      | `boolean` | `straws` of the review being created | required |

#### Returns

Returns the created [review object](#review-object) if successful, and returns an [errors object](#errors-object) otherwise.

---

### Edit a Review

_Edits an existing review of that the current user created, **requires authentication with a_
_cookie**_

#### `PUT /api/reviews/:id`

#### Path Parameters

| Parameter | Type | Description               | Notes    |
| :-------- | :--- | :------------------------ | :------- |
| `user_id`     |     `integer`       | `user_id` of the review being created   | required |
| `restaurant_id`    |     `integer`         | `restaurant` of the review being created  | required |
| `body`       |     `text`       | `body` of the review being created     | required |
| `rating`       |     `integer`       | `rating` of the review being created     | required |
| `bags`      | `boolean` | `bags` of the review being created | required |
| `utensils`      | `boolean` | `utensils` of the review being created | required |
| `napkins`      | `boolean` | `napkins` of the review being created | required |
| `cups`      | `boolean` | `cups` of the review being created | required |
| `bowls`      | `boolean` | `bowls` of the review being created | required |
| `straws`      | `boolean` | `straws` of the review being created | required |

#### Returns

Returns the edited [review object](#review-object) if successful, and returns an [errors object](#errors-object) otherwise.

---

### Delete a Review

_Deletes an existing review of that the current user created, **requires authentication with a_
_cookie**_

#### `DELETE /api/reviews/:id`

#### Path Parameters

| Parameter | Type | Description                 | Notes    |
| :-------- | :--- | :------------------------   | :------- |
| `id`      | `ID` | `id` of the event to delete | required |

#### Returns

Returns a [success message](#success-message) if successful, and returns an [errors object](#errors-object) otherwise.

---

## Objects

### Current User Object

```json
{
  "id": 1,
  "username": "rickross",
  "email": "rickross@tastewaste.com",
  "photo": "https://www.google.com/search?q=finger+guns+guy&tbm=isch&source=iu&ictx=1&fir=NqkGVpsqHeK3NM%252CLeC3t3e1S52nfM%252C_&vet=1&usg=AI4_-kTjuq1kx428c18x1wd1YA3BvyUHoQ&sa=X&ved=2ahUKEwipmKOT8cnuAhVLK80KHQxhCrQQ9QF6BAgGEAE#imgrc=NqkGVpsqHeK3NM",
  "zip_code": 80205,
}
```

### User Object

```json
{
  "id": 1,
  "username": "rickross",
  "email": "rickross@tastewaste.com",
  "photo": "https://www.google.com/search?q=finger+guns+guy&tbm=isch&source=iu&ictx=1&fir=NqkGVpsqHeK3NM%252CLeC3t3e1S52nfM%252C_&vet=1&usg=AI4_-kTjuq1kx428c18x1wd1YA3BvyUHoQ&sa=X&ved=2ahUKEwipmKOT8cnuAhVLK80KHQxhCrQQ9QF6BAgGEAE#imgrc=NqkGVpsqHeK3NM",
  "zip_code": 80205,
}
```

### Success Message

```json
{
  "message": "success"
}
```

### Logged Out Message

```json
{
  "message": "User Logged out"
}
```

### Errors Object

```json
{
  "errors": "Error Message Here"
}
```

### Restaurant Object

```json
{
  "id": 41,
  "name": "Joann's Fine Foods",
  "description": "Mod patio bar serving beer, wine, cocktails & punches along with burgers from adjacent food trailer.",
  "photo": "https://lh5.googleusercontent.com/p/AF1QipMGcG9qu0sHZz1O7cDdaoUA_ngMv3nKAoorEhyD=w408-h348-k-no",
  "address": "1224 South Congress Ave.",
  "city": "Austin",
  "state": "TX",
  "zip_code": 78704,
  "long": 30.251818844297492, 
  "lat": -97.74915286024701,
}
```

### Review Object

```json
{
  "id": 23,
  "user_id": 1,
  "restaurant_id": 41,
  "body": "Restaurant really cares about their carbon footprint!",
  "rating": 5,
  "bags": true,
  "utensils": true,
  "napkins": false,
  "cups": true,
  "bowls": true,
  "straws": false,
  "createdAt": "2020-10-18T20:26:34.256Z",
  "updatedAt": "2020-10-18T20:26:34.256Z",
}
```
