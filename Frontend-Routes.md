# User-facing routes

## `/login`

Log In Page

### API Routes Used

* `POST /api/session`

## `/signup`

Sign Up Page

### API Routes Used

* `GET /api/signup/{1-10}`
* `POST /api/users`
* `POST /api/sites`

## `/` {User toggle}

Authentication required to access

Navigation bar, Post Feed, Posts by friends, Recent rounds purchased, Rounds unredeemed, Purchase Round button

### API Routes Used

* `GET /api/sesssion/user`
* `GET /api/rounds/user/:id/onme`
* `GET /api/rounds/user/:id`
* `GET /api/user/:id/buddies`
* `GET /api/rounds/create`

## `/` {Owner toggle}

Authentication as owner required to access

Navigation bar, Analytics dashboard, link to claim funds, link to business site, Toggle to Owner's User site

* `GET /api/rounds/site/:id`
* `GET /api/payments/site/:id`

## `/users/:id` User Profile (Non-Owner User)

Authentication required

Navigation bar, Site Feed with rounds at each site and rating, sidebar to toggle site feed, Buddies list with buddies and their last round, rounds I've recent sent, Purchase Round button

* `GET /api/rounds/create`
* `GET /api/users/:id/rounds`
* `GET /api/users/:id/sites`
* `GET /api/sites/:id/`
* `GET /api/sites/:id/users`
* `GET /api/users/:id/comments`
* `GET /api/users/:id/ratings`
* `GET /api/rounds/:id`
* `POST /api/rounds/:id/review`

## `/users/:id` User Profile (Non-Owner User)

Authentication required

Navigation bar, Site Feed with rounds at each site and rating, sidebar to toggle site feed, Buddies list with buddies and their last round, rounds I've recent sent, Purchase Round button

* `GET /api/rounds/create`
* `GET /api/users/:id/rounds`
* `GET /api/users/:id/sites`
* `GET /api/sites/:id/`
* `GET /api/sites/:id/users`
* `GET /api/users/:id/comments`
* `GET /api/users/:id/ratings`
* `GET /api/rounds/:id`
* `POST /api/rounds/:id/review`


* `PUT /api/listings/:id/reviews`
* `DELETE /api/listings/:id/reviews`
* `DELETE /api/session`

## `/listings/:id`

Authentication required to access

Navigation bar, booking search form, reviews of this listing, book this listing, user profile button, logout button

### API Routes Used

* `GET /api/listings`
* `GET /api/bookings`
* `GET /api/listings/:id`
* `GET /api/listings/:id/reviews`

## `/bookings/`

Authentication required to access

Navigation bar, booking form

### API Routes Used

* `POST /api/listings/:id/bookings`

## `/bookings/:id`

Authentication required to access

Navigation bar, booking form

### API Routes Used

* `PUT /api/bookings/:id`
* `DELETE /api/bookings/:id`
