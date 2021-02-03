# Schema for PostgresQL using Sequelize ORM

## `Users`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `email`           | varchar(200)| not null, unique          |
| `hashedPassword`  | varchar(20) | not null                  |
| `firstName`       | varchar(50) | not null                  |
| `lastName`        | varchar(50) | not null                  |
| `address`         | varchar(256) | not null     |
| `zip`             | integer(5)  | not null     |
| `imgUrl`         | varchar(1000)  |      |
| `buddiesListId`    | integer       | foreign key  |
| `ownersId`          | integer     | foreign key|
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- Sequelize `hasMany` `Sites` association
- Sequelize `hasMany` `Orders` association
- Sequelize `hasMany` `Posts` association
- Sequelize `hasMany` `Buddies` association
- Sequelize `hasMany` `Likes` association
- Sequelize `hasMany` `Comments` association
- Sequelize `hasMany` `Favorites` association
- Sequelize `hasMany` `Saved` association
- Sequelize `hasMany` `Owners` association

## `Sites`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `name`          | string     | not null    |
| `address`          | varchar(256)     |  not null   |
| `city`         | varchar(100)     |  not null    |
| `state`           | varchar(2)  | not null                  |
| `zip`           | varchar(5)  | not null                  |
| `website`     | varchar(256)     |                  |
| `facebook`    | varchar(256)     |                 |
| `twitter`     | varchar(256)     |                   |
| `instagram`          | varchar(256)     |     |
| `menuId`          | integer     | foreignKey     |
| `ownerId`          | integer     | foreignKey     |
| `reviewId` | integer   | foreignKey |    
| `active`          | integer     |     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- `menuId` references `Menu` table
- `ownerId` references `Owners` table
- Sequelize `hasOne` `Menu` association
- Sequelize `hasMany` `Owners` association
- Sequelize `hasMany` `Users` association
- Sequelize `hasMany` `Favorites` association
- Sequelize `hasMany` `Rounds` association
- Sequelize `hasMany` `Saved` association

## `Menu`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `itemId`          | integer     | not null, foreign key     |
| `siteId`          | integer     | not null, foreign key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- `itemId` references `Items` table
- `siteId` references `Sites` table
- Sequelize `hasOne` `Site` association
- Sequelize `hasMany` `Items` association

## `Items`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `name`            | varchar(256)| not null               |
| `description`     | varchar(2000)|                        |
| `ratingId`        | integer     | foreign key |
| `roundItemId`         | integer     | foreign key |
| `menuId`          | integer     | foreign key |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- `ratingId` references `Ratings` table
- `roundId` references `Rounds` table
- `menuId` references `Menus` table
- `createdBy` references `Users` table
- Sequelize `hasMany` `Ratings` association
- Sequelize `hasMany` `RoundItems` association
- Sequelize `hasMany` `Menus` association
- Sequelize `hasMany` `Favorites` association

## `ItemRatings`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `itemId`          | integer     | not null, foriegn key     |
| `rating`         | integer     | not null     |
| `content`         | varchar(2000)     | not null     |
| `roundId`        |  integer | not null, foriegn key  |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- `itemId` references `Items` table
- `roundId` references `Rounds` table
- Sequelize `hasOne` `Items` association
- Sequelize `hasOne` `Rounds` association

## `Comments`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `postId`              | integer     | not null, foriegn key     |
| `content`          | varchar(2000)     | not null     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- `postId` references `Posts` table
- Sequelize `hasMany` `Likes` association
- Sequelize `belongsTo` `Posts` association

## `Posts`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `image_url`              | varchar(1000)     |  not null, default value   |
| `content`              | varchar(2000)     | not null     |
| `userId`              | integer     | not null, foriegn key     |
| `roundId`              | integer     | not null, foriegn key     |
| `likesId`              | integer     | not null, foriegn key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- `userId` references `Users` table
- `roundId` references `Rounds` table
- `likesId` references `Likes` table
- Sequelize `belongsTo` `Users` association
- Sequelize `belongsTo` `Rounds` association
- Sequelize `hasMany` `Likes` association
- Sequelize `hasMany` `Comments` association

## `Rounds`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `status`              | varchar(50)     | not null, primary key     |
| `userId`              | integer     | not null, foreign key     |
| `roundItemId`              | integer     | not null, foreign key     |
| `siteId`              | integer     | not null, foreign key     |
| `paymentId`              | integer     | not null, foreign key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- `userId` references `Users` table
- `roundItemId` references `OrderItems` table
- `siteId` references `Sites` table
- `paymentId` references `Payments` table
- Sequelize `belongsTo` `Users` association
- Sequelize `belongsTo` `Site` association
- Sequelize `hasMany` `RoundItems` association
- Sequelize `hasMany` `ItemRatings` association
- Sequelize `belongsTo` `Payments` association
- Sequelize `belongsTo` `Posts` association

## `RoundItem`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `itemId`          | integer     | not null, foreign key     |
| `roundId`         | integer     | not null, foreign key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

`itemId` references `Items` table
`roundId` references `Rounds` table
- Sequelize `belongsTo` `Items` association
- Sequelize `belongsTo` `Rounds` association

## `Likes`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `commentId`          | integer     | not null, foreign key     |
| `userId`          | integer     | not null, foreign key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

`commentsId` references `Comments` table
`userId` references `Users` table
-Sequelize `belongsTo` `Comments` association
-Sequelize `belongsTo` `Users` association

## `Saved`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `siteId`          | integer     | not null, foreign key     |
| `userId`          | integer     | not null, foreign key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

`siteId` references `Sites` table
`userId` references `Users` table
-Sequelize `belongsTo` `Sites` association
-Sequelize `belongsTo` `Users` association

## `Favorites`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `itemId`          | integer     | not null, foreign key     |
| `userId`          | integer     | not null, foreign key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

`itemId` references `Items` table
`userId` references `Users` table
-Sequelize `belongsTo` `Users` association
-Sequelize `belongsTo` `Items` association

## `Buddies`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `ownerId`          | integer     | not null, foreign key     |
| `buddyId`          | integer     | not null, foreign key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

`ownerId` references `Users` table
`buddyId` references `Users` table
-Sequelize `hasMany` `Users` association

## `Payments`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `paymentStatus`   | varchar(50)     | not null, default: pending     |
| `paymentType`   | varchar(50)     | not null,     |
| `roundId`   | varchar(50)     | not null, foreign key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

`roundId` references `Rounds` table
-Sequelize `hasMany` `Rounds` association

## `Owners`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `userId`          | integer     | not null, foreign key     |
| `siteId`          | integer     | not null, foreign key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

`userId` references `Users` table
`siteId` references `Sites` table
-Sequelize `hasMany` `Users` association
-Sequelize `hasMany` `Sites` association