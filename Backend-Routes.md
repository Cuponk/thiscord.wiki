# Backend Routes

## HTML

- `GET /` - `StaticPagesController#FrontendIndex`

## API Endpoints

### `users`

- `GET /api/users/:userId` - returns user by id
- `POST /api/users` - sign up
- `DELETE /api/users/:userId` deletes specified user

### `session`

- `GET /api/session` - restore session
- `POST /api/session` - log in
- `DELETE /api/session` - log out

### `server`

- `GET /api/server` - returns the server

### `message`

- `POST /api/message` - send a message
- `DELETE /api/message/:message_id` - delete a message

### `channels`

channels

- `GET /api/channels/:channel_id` - returns a channel
- `POST /api/channels` - create a channel
- `DELETE /api/channels/:channel_id` - delete a channel

