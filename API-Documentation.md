API routes are not user-facing and should only be used by developers.

Resources:

- [Users](#users)
- [Decks](#decks)
- [Saved](#ratings)
- [Cupboards](#cupboards)

---
## Users

Endpoints for the `Users` resource:

- [Log In](#log-in) - `POST /api/session`
- [Sign Up](#sign-up) - `POST /api/users`
- [Log Out](#log-out) - `DELETE /api/session`
- [Retrieve Single User](#retrieve-single-user) - `GET //api/session`

---
### Log In

Logs in an existing user

#### `POST /api/login`

#### Body Parameters

| Parameter    | Type     | Description                                  | Notes    |
| :----------- | :------- | :------------------------------------------- | :------- |
| `email or username`      | `string` | email or username of the user logging in           | required |
| `password`   | `string` | `password` of the user logging in            | required |

#### Returns

Returns a [current user object](#current-user-object) if successful and sets an
JWT token cookie, and returns an error otherwise.

---

### Sign Up

Creates a new user

#### `POST /api/signup`

#### Body Parameters

| Parameter         | Type     | Description                         | Notes                        |
| :---------------- | :------- | :---------------------------------- | :--------------------------- |
| `username`        | `string` | Desired `username` of the new user  | required                     |
| `email`           | `string` | Desired `email` of the new user     | required                     |
| `password`        | `string` | Desired `password` of the new user  | required                     |
| `confirmPassword` | `string` | Repeated `password` of the new user | required, same as `password` |

#### Returns

Returns a [current user object](#current-user-object) if successful and sets an
JWT token cookie, and returns an error otherwise.

---


## Decks

Endpoints for the `decks` resource:

- [Retrieve all saved decks](#retrieve-saved-decks) - `GET /api/decks`
- [Retrieve a single deck](#retrieve-a-single-Recipe) - `GET /api/decks/:id`
- [Retrieve decks by a specific tag](#retrieve-decks-by-tag) - `GET /api/decks/:tagId`

---

### Retrieve Saved Decks

Retrieves all saved decks

#### `GET /api/decks`

#### Query Parameters

Filters

| Parameter | Type     | Description                                                           | Notes                               |
| :-------- | :------- | :-------------------------------------------------------------------- | :---------------------------------- |
| `limit`   | `number` | `limit` of how many Recipes can be retrieved at one time              | optional, default of 10|                     |

#### Returns

Returns an array of [Deck objects](#Deck-object)s if successful, and returns
an error otherwise

---

### Retrieve a Single Deck

Retrieves a single Deck with the specified id

#### `GET /api/deck/:id`

#### Path Parameters

| Parameter | Type | Description                    | Notes    |
| :-------- | :--- | :----------------------------- | :------- |
| `id`      | `ID` | `id` of the deck to retrieve | required |

#### Returns

Returns a [Deck object](#Deck-object) if successful, and returns an error
otherwise.
### Retrieve Decks by Tag

Retrieves all decks of a specified tag

#### `GET /api/deck/:tagId`

#### Path Parameters

| Parameter | Type | Description                    | Notes    |
| :-------- | :--- | :----------------------------- | :------- |
| `id`      | `ID` | `id` of the tag to retrieve | required |

#### Returns

Returns an array of [Deck objects](#Deck-objects) if successful, and returns an error
otherwise.

## Ratings

Endpoints for the `Ratings` resource:

- [Retrieve All Ratings For A Recipe](#retrieve-all-Ratings) - `GET /api/recipes/id/Ratings`


---

### Retrieve All Ratings

Retrieves all the Ratings. API route.

#### `GET /api/recipes/:id/ratings`

#### Query Parameters

Filters

| Parameter | Type     | Description                                                           | Notes                               |
| :-------- | :------- | :-------------------------------------------------------------------- | :---------------------------------- |
| `limit`   | `number` | `limit` of how many Ratings can be retrieved at one time              | optional, default of 20, max of 100 |
| `cursor`  | `number` | a `cursor` for use in pagination, starting point of the list returned | optional                            |

#### Returns

Returns an array of [Rating object](#Rating-object)s if successful, and returns
an error otherwise

<!-- ---

### Retrieve a Single Rating

Retrieves a single Rating with the specified id

#### `GET /Ratings/:id`

#### Path Parameters

| Parameter | Type | Description                   | Notes    |
| :-------- | :--- | :---------------------------- | :------- |
| `id`      | `ID` | `id` of the Rating to retrieve | required |

#### Returns

Returns a [Rating object](#Rating-object) if successful, and returns an error
otherwise. -->

---

### Create a Rating

Creates a new rating for the current recipe, **requires authentication with a
cookie**

#### `POST api/recipes/rateRecipe`

#### Body Parameters

| Parameter     |        Type          | Description                                   | Notes    |
| :------------ | :------------------: | :-------------------------------------------- | :------- |
| `recipeId`  | non-empty `integer`  | Id for the `recipe` being reviewed        | required |
| `starRating`  | non-empty `integer`  | rating for the `recipe` being reviewed        | required |
| `content`     |    `text`            | review of the `recipe`                        |          |


#### Returns

Returns the created [review object](#review-object) if successful, and returns an
error otherwise.

---

### Edit a Rating

Edits the current rating for the current recipe, **requires authentication with a
cookie**

#### `PATCH api/recipes/rateRecipe``

#### Body Parameters

| Parameter     |          Type         | Description                               | Notes    |
| :------------ | :-------------------: | :---------------------------------------- | :------- |
| `recipeId`  | non-empty `integer`  | Id for the `recipe` being reviewed        | required |
| `starRating`  | non-empty `integer`   | rating for the `recipe` being reviewed    | required |
| `id`          |    `integer`          | id of the `recipe` to be rated            | required |


#### Returns

Returns the edited [rating object](#review-object) if successful, and returns an
error otherwise.

---

### Delete a Rating

Deletes a rating for the current user, **requires authentication with a
cookie**

#### `DELETE api/recipes/deleteRateRecipe`

#### Body Parameters

| Parameter      |        Type         | Description                               | Notes    |
| :------------- | :-----------------: | :---------------------------------------- | :------- |
| `recipeId`  | non-empty `integer`  | Id for the `recipe` being reviewed        | required |
| `id`           |    `integer`         | id of the `recipe` to be rated            | required |


#### Returns

Returns a [success message](#success-message) if successful, and returns an
error otherwise.

---

#### Add Recipe to Cupboard
Adds the recipe to the specified cupboard. Creates an instance in the Cupboard_Recipes join table.

#### `POST /api/recipes/saveRecipe`

#### Path Parameters
| Parameter       | Type     | Description                                              | Notes    |
| :-------------- | :------- | :------------------------------------------------------- | :------- |
| `id`            | `ID`     | `id` of the recipe to add                                | required |
| `cupboardName`  | `string` | `name` of the cupboard that the recipe is being added to | required |
| `cooked`        | `boolean`| value indicating if the recipe has been cooked           | required, default false |
| `favorited`     | `boolean`| value indicating if the recipe has been favorited        | required  default false|
#### Returns
Returns the a [success message](#success-message) if successful, and returns an
error otherwise.

---

#### Delete Recipe from Cupboard
Deletes the recipe from the specified cupboard

#### `DELETE /api/recipes/unsaveRecipe`

#### Path Parameters
| Parameter       | Type     | Description                                                | Notes    |
| :-------------- | :------- | :--------------------------------------------------------- | :------- |
| `id`            | `ID`     | `id` of the recipe to delete                               | required |
| `Name`         | `string` | `name` of the cupboard that the recipe is being deleted fro | required |


#### Returns
Returns the a [success message](#success-message) if successful, and returns an
error otherwise.

---

#### Switch Recipe to cooked cupboard
Changes the cupboard that the recipe is in.

#### `PATCH /api/recipes/cookRecipe`

#### Path Parameters
| Parameter       | Type     | Description                                                | Notes    |
| :-------------- | :------- | :--------------------------------------------------------- | :------- |
| `id`            | `ID`     | `id` of the recipe to move                                 | required |
| `cupboardId`    | `ID`     | `id` of the cupboard that the recipe is being moved to     | required |

Returns the a [success message](#success-message) if successful, and returns an
error otherwise.
#### `PATCH /api/recipes/uncookRecipe`

#### Path Parameters
| Parameter       | Type     | Description                                                | Notes    |
| :-------------- | :------- | :--------------------------------------------------------- | :------- |
| `id`            | `ID`     | `id` of the recipe to move                                 | required |
| `cupboardId`    | `ID`     | `id` of the cupboard that the recipe is being moved to     | required |

Returns the a [success message](#success-message) if successful, and returns an
error otherwise.

#### `PATCH /api/recipes/favoriteRecipe`

#### Path Parameters
| Parameter       | Type     | Description                                                | Notes    |
| :-------------- | :------- | :--------------------------------------------------------- | :------- |
| `id`            | `ID`     | `id` of the recipe to move                                 | required |
| `cupboardId`    | `ID`     | `id` of the cupboard that the recipe is being moved to     | required |

#### Returns
Returns the a [success message](#success-message) if successful, and returns an
error otherwise.

#### `PATCH /api/recipes/unfavoriteRecipe`

#### Path Parameters
| Parameter       | Type     | Description                                                | Notes    |
| :-------------- | :------- | :--------------------------------------------------------- | :------- |
| `id`            | `ID`     | `id` of the recipe to move                                 | required |
| `cupboardId`    | `ID`     | `id` of the cupboard that the recipe is being moved to     | required |


#### Returns
Returns the a [success message](#success-message) if successful, and returns an
error otherwise.



---
