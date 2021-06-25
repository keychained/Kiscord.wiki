# HTML

* `GET /StaticPagesController#root`

# API Endpoints

`users`

* `GET /api/users/:id` - Returns all information on the specified user
* `POST /api/users` - Sign up

`session`

* `POST /api/session` - Sign in
* `DELETE /api/session/` - Sign Out

`servers`

* `GET /api/servers` - Returns all servers created by a user(filtered by `data`/`params`)
* `GET /api/servers/:id` - Returns all information on the specified server
* `POST /api/servers/` - Creates a new server
* `DELETE /api/servers/:id` - Deletes the specified server

`channels`

* `GET /api/channels/:server_id` - Returns all channels within the specified server
* `GET /api/channels/:server_id/:id` - Returns the specified channel within the server
* `POST /api/channels/:server_id/` - Creates a new channel within the server
* `DELETE /api/channels/:server_id/:id` - Deletes the specified channel

`messages`

* `GET /api/messages/:channel_id` - Returns all messages within the specified channel
* `POST /api/messages/:channel_id/` - Creates a new messages within the specified channel
