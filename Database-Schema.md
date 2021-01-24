[[/images/GameScapeSchema.png|alttext]]
## `Users`

| column name      | data type | details                   |
| :--------------- | :-------: | :------------------------ |
| `id`             |  integer  | not null, primary key     |
| `username`       |  string   | not null, unique |
| `email`          |  string   | not null, unique |
| `hashedPassword` |  string   | not null                  |
| `createdAt`      | datetime  | not null                  |
| `updatedAt`      | datetime  | not null                  |

- Sequelize `hasMany` `Decks` association
- Sequelize `belongsToMany` `Decks` through `UserSavedDecks`

## `Decks`

| column name | data type | details                        |
| :---------- | :-------: | :----------------------------- |
| `id`        |  integer  | not null, primary key          |
| `creatorId`    |  integer  | not null, indexed, foreign key |
| `createdAt` | datetime  | not null                       |
| `updatedAt` | datetime  | not null                       |

- `creatorId` references `Users` table`
- Sequelize `belongsTo` `Users` association
- Sequelize `belongsToMany` `Users` through `UserSavedDecks` association
- Sequelize `belongsToMany` `Tags` through `DeckTags` association
- Sequelize `hasMany` `Questions` association

## `UserSavedDecks` (Join Table)

| column name    | data type | details               |
| :------------- | :-------: | :-------------------- |
| `id`           |  integer  | not null, primary key |
| `userId`         |  integer   | not null, foreign key         |
| `deckId`         |  integer   | not null, foreign key         |

## `Questions`

| column name  | data type | details                 |
| :----------- | :-------: | :---------------------- |
| `id`         |  integer  | not null, primary key   |
| `question` |  string  | not null  |
| `answer`   |  string  | not null |
| `createdAt` | datetime  | not null                       |
| `updatedAt` | datetime  | not null                       |

## `Tags`

| column name  | data type | details                |
| :----------- | :-------: | :--------------------- |
| `id`         |  integer  | not null, primary key  |
| `name`     |  string(30)  | not null  |
| `createdAt`  | datetime  | not null               |
| `updatedAt`  | datetime  | not null               |

- Sequelize `belongsToMany` `Decks` through `DeckTags`

## `DeckTags` (Join Table)

| column name  | data type | details                |
| :----------- | :-------: | :--------------------- |
| `id`         |  integer  | not null, primary key  |
| `deckId`     |  integer  | not null, foreign key  |
| `tagId`     |  integer | not null, foreign key  |
| `createdAt`  | datetime  | not null               |
| `updatedAt`  | datetime  | not null               |
