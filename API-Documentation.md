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

- [Retrieve all saved decks](#retrieve-saved-decks) - `GET /api/savedDecks`
- [Retrieve all decks](#retrieve-decks) - `GET /api/decks`
- [Retrieve a single deck](#retrieve-a-single-Recipe) - `GET /api/decks/:id`
- [Retrieve decks by a specific tag](#retrieve-decks-by-tag) - `GET /api/decks/:tagId`

---

### Retrieve Saved Decks

Retrieves all saved decks

#### `GET /api/savedDecks`

#### Query Parameters

Filters

| Parameter | Type     | Description                                                           | Notes                               |
| :-------- | :------- | :-------------------------------------------------------------------- | :---------------------------------- |
| `limit`   | `number` | `limit` of how many Recipes can be retrieved at one time              | optional, default of 10|                     |

#### Returns

Returns an array of [Deck objects](#Deck-object)s if successful, and returns
an error otherwise

---

### Retrieve Decks

Retrieves all decks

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
