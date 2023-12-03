Backend Routes

# HTML
* `GET /` - `StaticPagesController#FrontendIndex`

# API Endpoints
## `users`
* `GET /api/users/:id` - show user profile page
* `POST /api/users` - create user
* `PATCH /api/users/:id` - update user profile

## `session`
* `GET /api/session` - restore session
* `POST /api/session` - log in
* `DELETE /api/session` - log out

## `businesses`
* `GET /api/businesses` - returns list of all businesses
* `POST /api/businesses` - creates new business
* `GET /api/reviews/:business_id` - returns business of specific id
* `PATCH /api/reviews/:business_id` - updates business of specific id
* `DELETE /api/reviews/:business_id` - deletes business of specific id

## `reviews`
* `GET /api/reviews` - returns list of all reviews
* `POST /api/reviews` - creates a review
* `GET /api/reviews/:review_id` - returns review of specific id
* `PATCH /api/reviews/:review_id` - updates review of specific id
* `DELETE /api/reviews/:review_id` - deletes review of specific id
