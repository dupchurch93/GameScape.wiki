API routes are not user-facing and should only be used by developers.

Resources:

- [Users](#users)
- [Recipes](#recipes)
- [Ratings](#ratings)
- [Cupboards](#cupboards)

---
## Users

Endpoints for the `Users` resource:

- [Log In](#log-in) - `POST /session`
- [Sign Up](#sign-up) - `POST /users`
- [Log Out](#log-out) - `DELETE /session`
- [Retrieve Single User](#retrieve-single-user) - `GET /users/:id`

---
### Log In

Logs in an existing user

#### `POST /login`

#### Body Parameters

| Parameter    | Type     | Description                                  | Notes    |
| :----------- | :------- | :------------------------------------------- | :------- |
| `email`      | `string` | `or `email` of the user logging in           | required |
| `password`   | `string` | `password` of the user logging in            | required |

#### Returns

Returns a [current user object](#current-user-object) if successful and sets an
HTTP-only auth cookie, and returns an error otherwise.

---

### Sign Up

Creates a new user

#### `POST /users/register`

#### Body Parameters

| Parameter         | Type     | Description                         | Notes                        |
| :---------------- | :------- | :---------------------------------- | :--------------------------- |
| `username`        | `string` | Desired `username` of the new user  | required                     |
| `email`           | `string` | Desired `email` of the new user     | required                     |
| `password`        | `string` | Desired `password` of the new user  | required                     |
| `confirmPassword` | `string` | Repeated `password` of the new user | required, same as `password` |

#### Returns

Returns a [current user object](#current-user-object) if successful and sets an
HTTP-only auth cookie, and returns an error otherwise.

---


## Recipes

Endpoints for the `recipes` resource:

- [Retrieve All Recipes](#retrieve-all-Recipes) - `GET /recipes`
- [Retrieve a Single Recipe](#retrieve-a-single-Recipe) - `GET /recipes/:id`

---

### Retrieve All Recipes

Retrieves all the Recipes

#### `GET /recipes`

#### Query Parameters

Filters

| Parameter | Type     | Description                                                           | Notes                               |
| :-------- | :------- | :-------------------------------------------------------------------- | :---------------------------------- |
| `limit`   | `number` | `limit` of how many Recipes can be retrieved at one time              | optional, default of 20, max of 100 |
| `cursor`  | `number` | a `cursor` for use in pagination, starting point of the list returned | optional                            |

#### Returns

Returns an array of [Recipe object](#Recipe-object)s if successful, and returns
an error otherwise

---

### Retrieve a Single Recipe

Retrieves a single Recipe with the specified id

#### `GET /recipes/:id`

#### Path Parameters

| Parameter | Type | Description                    | Notes    |
| :-------- | :--- | :----------------------------- | :------- |
| `id`      | `ID` | `id` of the Recipe to retrieve | required |

#### Returns

Returns a [Recipe object](#Recipe-object) if successful, and returns an error
otherwise.

## Cupboards

Endpoints for the `Cupboards` resource:

- [Retrieve All Cupboards](#retrieve-all-Cupboards) - `GET /Cupboards`
- [Retrieve a Single Cupboard](#retrieve-a-single-Cupboard) - `GET /Cupboards/:id`

---

### Retrieve All Cupboards

Retrieves all the Cupboards

#### `GET /cupboards/saved`

#### Query Parameters

Filters

| Parameter | Type     | Description                                                           | Notes                               |
| :-------- | :------- | :-------------------------------------------------------------------- | :---------------------------------- |
| `limit`   | `number` | `limit` of how many Cupboards can be retrieved at one time            | optional, default of 20, max of 100 |
| `cursor`  | `number` | a `cursor` for use in pagination, starting point of the list returned | optional                            |

#### Returns

Returns an array of [Cupboard object](#Cupboard-object)s if successful, and returns
an error otherwise

---

### Retrieve a Single Cupboard

Retrieves a single Cupboard with the specified id

#### `GET /cupboards/:cupboardname`

#### Path Parameters

| Parameter | Type | Description                      | Notes    |
| :-------- | :--- | :------------------------------- | :------- |
| `name`      | `string` | `name` of the Cupboard to retrieve | required |

#### Returns

Returns a [Cupboard object](#Cupboard-object) if successful, and returns an error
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
