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

### `directM`

- `GET /api/directM/:userId` - returns direct message
- `DELETE /api/directM/:userId` - deletes direct message