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

* `GET /api/session/user`
* `GET /api/sesssion/user`
* `GET /api/rounds/user/:id/onme`
* `GET /api/rounds/user/:id`
* `GET /api/user/:id/buddies`
* `GET /api/rounds/create`
* `POST /api/rounds/`
* `POST /api/rounds/:id/comment`
* `POST /api/rounds/:id/like`
* `GET /api/rounds/:id`

## `/` {Owner toggle}

Authentication as owner required to access

Navigation bar, Analytics dashboard, link to claim funds, link to business site, Toggle to Owner's User site

* `GET /api/session/user`
* `GET /api/rounds/site/:id`
* `GET /api/payments/site/:id`
* Dashboard will include multiple api routes to retrieve data analytics based on date - TBD

## `/users/:id` User Profile (Non-Owner User)

Authentication required

Navigation bar, Site Feed with rounds at each site and rating, sidebar to toggle site feed, Buddies list with buddies and their last round, rounds I've recent sent, Purchase Round button

* `GET /api/session/user`
* `GET /api/rounds/create`
* `GET /api/user/:id/buddies`
* `GET /api/users/:id/rounds`
* `GET /api/users/:id/sites`
* `GET /api/users/:id/sites/rounds`
* `GET /api/users/:id/rounds/items`
* `GET /api/users/:id/rounds/recent`
* `GET /api/users/:id/rounds/comments`
* `GET /api/users/:id/rounds/reviews`
* `GET /api/users/:id/comments`
* `GET /api/users/:id/ratings`
* `GET /api/rounds/:id`
* `POST /api/rounds/:id/review`
* `GET /api/users/:id/rounds/:id`
* `POST /api/sites/:id/items/favorite`

## `/sites/:id`

Authentication not required to access

Navigation bar, Site Search Bar, Sites feed with site cards, google maps api

### API Routes Used

* `GET /api/session/user`
* `GET /api/user/buddies`
* `GET /api/sites/:id`
* `GET /api/sites/:id/rounds`
* `GET /api/sites/:id/comments`
* `GET /api/sites/:id/menus`
* `GET /api/sites/:id/users/:id`
* `GET /api/users/:id/rounds/:id`
* `GET /api/users/:id/sites/:id/like`
* `GET /api/round/:id/comments/`

## `/round/create`

Authentication required to access

Navigation bar, round form

### API Routes Used

* `POST /api/users/:id/rounds`

## `/sites/:id/create`

Authentication required to access

Navigation bar, menu form

### API Routes Used

* `POST /api/sites/:id/menu`
* `PUT /api/sites/:id/menu`
* `DELETE /api/sites/:id/menu`
