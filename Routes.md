### HTML
`GET / StaticPagesController#root`

### API Endpoints
### `users`
* `POST /api/users` - sign up

### `session`
* `POST /api/session - log in`
* `DELETE /api/session - log out`

### `homes`
* `GET /api/homes` - returns relevant homes (filtered by data/params)
* `GET /api/homes/:id` - returns home
* `POST /api/homes` - creates a home
* `PATCH /api/homes/:id` - edit a home
* `DELETE /api/homes/:id` - remove a home

### `saved homes`
* `POST /api/homes/:homes_id/likes` - save a home
* `DELETE /api/homes/:homes_id/likes` - unsave a home

Note: saves does not include a GET route because we will have these routes render the api/homes/show.json.jbuilder view. See Sample State.


***


### Frontend Routes
* `/` - splash page
* `/homes/rent` - homes for rent map and listing
* `/homes/buy` - homes to buy map and listing
* `/homes/new` - create a home
* `/homes/:homeId` - home show
* `/homes/:homeId/edit` - update a home