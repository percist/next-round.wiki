# User-facing routes

## `/signup`

### Sign Up Form Page

***

## `/` {User toggle}

### Home Page Container

### Routes Used (unvalidated)
* `POST /login`
* `POST /signup`

### API Routes Used (validated)
* `GET /api/rounds/buddies/:id`
* `GET /api/rounds/user/total`
* `GET /api/sites/user`
* `GET /api/users/:id`
* `GET /api/rounds/:id/comments`
* `GET /api/users/:id/buddies`
* `POST /api/sites`

***

### `/users/:id`

## User Page

### API Routes Used
* `GET /api/users/:id`
* `GET /api/rounds/users/:id/claimed`
* `GET /api/users/:id/buddies/:id`
* `DELETE /api/users/:id/buddies/:id`
* `POST /api/users/:id/buddies/:id`
* `GET /api/users/:id`
* `GET /api/rounds/:id/comments`
* `PATCH /api/rounds/:id/comments`
* `DELETE /api/rounds/:id/comments`

***

## `/users/round`

### Round Send Form 

### API Routes Used
* `POST /api/rounds`

***

## `/users/:id/round`

### Round Redeem Form

### API Routes Used
* `GET /api/rounds/users/:id`
* `PATCH /api/rounds/:id`
* `GET /api/users/:id`

***

## `/sites/:siteId`

### Site Page

### API Routes Used
* `GET /api/sites/:id/owners`
* `GET /api/sites/:id`
* `GET /api/rounds/sites/:id`
* `GET /api/rounds/rounditems/:id
* `GET /api/users/:id`
* `GET /api/rounds/:id/comments`
* `PATCH /api/rounds/:id/comments`
* `DELETE /api/rounds/:id/comments`

***

## `/sites/:siteId/menu`

### Site Menu Page

### API Routes Used
* `GET /api/sites/:id`
* `GET /api/sites/:id/items`
* `POST /api/sites/:id/items`
* `PATCH /api/sites/:id/items`
* `DELETE /api/sites/:id/items/:id`
* `PATCH /api/sites/:id/items/:id`

***

## `/search`

### Search Page

### API Routes Used
* `GET /api/users/:id/buddies`
* `GET /api/users/:query`
* `DELETE /api/users/:id/buddies/:id`
* `POST /api/users/:id/buddies/:id`

***

## `*`

### 404 Not Found page