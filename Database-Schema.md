# Schema for PostgresQL using Sequelize ORM

## `Users`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `username`        | varchar(200)| not null, unique          |
| `email`           | varchar(200)| not null, unique          |
| `hashedPassword`  | varchar(20) | not null                  |
| `firstName`       | varchar(50) | not null                  |
| `lastName`        | varchar(50) | not null                  |
| `address`         | varchar(256) | not null     |
| `zip`             | integer(5)  | not null     |
| `imgUrl`         | varchar(1000)  |      |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- Sequelize `belongsToMany` `Sites` association through Owners
- Sequelize `belongsToMany` `Users` association through Buddies as follower
- Sequelize `belongsToMany` `Users` association through Buddies as following
- Sequelize `belongsToMany` `Rounds` association through Rounds as hasSentRoundsTo
- Sequelize `belongsToMany` `Rounds` association through Rounds as hasReceivedRoundsFrom
- Sequelize `belongsToMany` `Round` association through RoundComments
- Sequelize `hasMany` `Round` association foreign key 'senderId'
- Sequelize `hasMany` `Round` association foreign key 'receiverId'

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
| `imgUrl`         | varchar(1000)  |      |
| `active`          | integer     |     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- Sequelize `belongsToMany` `Users` association through Owners
- Sequelize `belongsToMany` `Items` association through Menus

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

## `Items`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `name`            | varchar(256)| not null               |
| `description`     | varchar(2000)|                        |
| `price`         | integer     | |
| `order`          | integer| not null|
| `imgUrl`         | varchar(1000)  |      |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- Sequelize `belongsToMany` `Sites` association through Menus
- Sequelize `belongsToMany` `Rounds` association through RoundItems

## `RoundComments`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `userId`              | integer     | not null, foriegn key     |
| `roundId`              | integer     | not null, foriegn key     |
| `content`          | varchar(2000)     | not null     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- `userId` references `Users` table
- `roundId` references `Rounds` table
- Sequelize `belongsTo` `Users` association
- Sequelize `belongsTo` `Rounds` association

## `Rounds`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `status`              | varchar(50)     | not null, primary key     |
| `receiverId`              | integer     | not null, foreign key     |
| `senderId`              | integer     | not null, foreign key     |
| `comment`              | string(2000)     |      |
| `imgUrl`         | varchar(1000)  |      |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

- `receiverId` references `Users` table
- `senderId` references `Users` table
- Sequelize `belongsToMany` `Items` association through RoundItems
- Sequelize `belongsToMany` `Users` association through RoundComments
- Sequelize `belongsTo` `Users` association as senderId
- Sequelize `belongsTo` `Users` association as receiverId
- Sequelize `hasOne` `Payments` association
- Sequelize `hasOne` `ItemRatings` association
- Sequelize `belongsTo` `RoundItem` association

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
- Sequelize `hasOne` `Items` association
- Sequelize `hasOne` `Rounds` association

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

## `Payments`

| column name       | data type   | details                   |
|:------------------|:-----------:|:--------------------------|
| `id`              | integer     | not null, primary key     |
| `tip`   | integer     | not null     |
| `fee`   | integer     | not null     |
| `paymentType`   | varchar(50)     | not null,     |
| `roundId`   | varchar(50)     | not null, foreign key     |
| `createdAt`       | datetime    | not null                  |
| `updatedAt`       | datetime    | not null                  |

`roundId` references `Rounds` table
-Sequelize `belongsTo` `Rounds` association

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
-Sequelize `hasOne` `Users` association
-Sequelize `hasOne` `Sites` association

![image](https://github.com/percist/next-round/blob/master/Next-Round-DB.png)