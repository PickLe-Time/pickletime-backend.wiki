## 📑 API Endpoint Reference

### 🔐 Auth

| Method | Endpoint | Description | Request Body | Response |
|--------|----------|-------------|--------------|----------|
| `POST` | `/api/auth/login` | Login user and set cookie | `username`, `password` | `id`, `accessToken`, `username`, `displayName`, `role` |
| `DELETE` | `/api/auth/logout` | Logout and clear cookies | — | — |
| `POST` | `/api/auth/refresh` | Create and new access token if refresh token still valid| — | `id`, `username`, `displayName`, `role`, `accessToken` |

### 👤 Users

| Method | Endpoint | Description | Request Body | Response |
|--------|----------|-------------|--------------|----------|
| `GET` | `/api/users/` | Get all users | — | List of users |
| `GET` | `/api/users/:username` | Get user by username | — | User object |
| `GET` | `/api/users/:username/sessions` | Get sessions for a user | — | List of sessions |
| `POST` | `/api/users/:username/sessions` | Create session for user | `startTime`, `endTime` | Session object |
| `POST` | `/api/users` | Register new user | `username`, `password` | `username`, `id` |
| `PUT` | `/api/users/:id` | Update display name/password | `username`, `displayName`, `password` | `displayName` |
| `PATCH` | `/api/users/:id` | Partially update user fields | `username?`, `displayName?`, `password?`, `role?`, `settings?` | Updated user |
| `DELETE` | `/api/users/:username` | Delete user by username | — | — |
| `GET` | `/api/users/:username/settings` | Get user settings | — | Settings object |
| `PUT` | `/api/users/:username/settings` | Update user settings | `theme`, `color` | Updated settings |

### 🗓️ Sessions

| Method | Endpoint | Description | Request Body | Response |
|--------|----------|-------------|--------------|----------|
| `GET` | `/api/sessions/` | Get all sessions | — | List of sessions |
| `GET` | `/api/sessions/:sessionid` | Get session by ID | — | Session object |
| `DELETE` | `/api/sessions/:sessionid` | Delete session | — | — |
| `PUT` | `/api/sessions/:sessionid` | Update session times | `creationDate`, `startTime`, `endTime`,`username?` | Updated session |


