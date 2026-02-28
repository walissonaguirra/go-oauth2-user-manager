# Go OAuth2 User Manager

Backend API for user management with GitHub OAuth2 authentication, JWT session handling, and role-based access control (ACL).

## Features

- **GitHub OAuth2 Authentication** — Users sign up and log in via GitHub. Profile data (avatar, name, username, email, and other relevant info) is pulled automatically from the GitHub API.
- **JWT Token Management** — Issues, validates, and manages JWT access and refresh tokens for authenticated sessions.
- **ACL (Access Control)** — Create and manage roles and permissions. Assign roles to users for fine-grained access control.
- **Session & Login Info** — Tracks login metadata including IP address, user agent, and general session information.
- **User Management** — CRUD operations on user accounts with data synced from GitHub.

## Tech Stack

- **Language:** Go
- **Auth:** GitHub OAuth2 + JWT
- **API:** REST

## API Overview

### Auth

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/auth/github` | Redirect to GitHub OAuth2 |
| GET | `/auth/github/callback` | GitHub OAuth2 callback |
| POST | `/auth/refresh` | Refresh JWT token |
| POST | `/auth/logout` | Revoke session |

### Users

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/users` | List users |
| GET | `/users/:id` | Get user by ID |
| PUT | `/users/:id` | Update user |
| DELETE | `/users/:id` | Delete user |
| GET | `/users/me` | Get authenticated user |

### Roles & Permissions (ACL)

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/roles` | List roles |
| POST | `/roles` | Create role |
| PUT | `/roles/:id` | Update role |
| DELETE | `/roles/:id` | Delete role |
| POST | `/roles/:id/permissions` | Assign permissions to role |
| GET | `/permissions` | List permissions |
| POST | `/permissions` | Create permission |
| POST | `/users/:id/roles` | Assign roles to user |

### Sessions

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/sessions` | List active sessions |
| GET | `/sessions/:id` | Get session details (IP, user agent, etc.) |
| DELETE | `/sessions/:id` | Revoke session |

## User Model

Fields synced from GitHub on signup:

- `avatar_url`
- `name`
- `username` (login)
- `email`
- `bio`
- `location`
- `github_id`

## License

This project is licensed under the [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/) (Creative Commons Attribution-NonCommercial 4.0 International).

- **Commercial use is not permitted.**
- You must give appropriate credit to the original author.
- You are free to share and adapt for non-commercial purposes.

© Walisson Aguirra
