# REST API

The examples use a local Lean Forum instance at `http://127.0.0.1:8000`.
Keep the trailing slash on endpoint paths. Request bodies use JSON.

## Read posts

Anyone can read posts and comments. The list returns newest posts first and
defaults to 20 posts per page. Use `limit` and `offset` to choose a page.

```sh
curl 'http://127.0.0.1:8000/api/forum/posts/?limit=20&offset=0'
```

The list response contains `count`, `next`, `previous`, and `results`. The
pagination links are `null` when there is no page in that direction. Each
result has `id`, `author` (the numeric user ID), `author_name`, `title`, and
`created_at`. To read the post's `content` and its `comments`, use
`GET /api/forum/posts/{id}/`. Each comment has `id`, `author`, `author_name`,
`content`, and `created_at`.

## Register and authenticate

| Method and path | JSON body | Successful response |
| --- | --- | --- |
| `POST /api/register/` | `username`, `password`, matching `password2`, optional `email` | `201 Created` |
| `POST /api/token/` | `username`, `password` | `200 OK` with `access` and `refresh` tokens |
| `POST /api/token/refresh/` | `refresh` | `200 OK` with a new `access` token |

For authenticated requests, send the access token as `Authorization: Bearer <access>`.
Browser clients can also use a signed-in session with a CSRF token for writes.

## Write posts and comments

| Method and path | JSON body | Successful response |
| --- | --- | --- |
| `POST /api/forum/posts/` | `title`, `content` | `201 Created` with the submitted fields |
| `PUT /api/forum/posts/{id}/` | `title`, `content` | `200 OK` with the updated post |
| `PATCH /api/forum/posts/{id}/` | `title`, `content`, or both | `200 OK` with the updated post |
| `DELETE /api/forum/posts/{id}/` | None | `204 No Content` when requested by the post's author |
| `POST /api/forum/posts/{id}/comments/` | `content` | `201 Created` with the new comment |

For example, set `ACCESS_TOKEN` to the access token for your local account,
then create a post:

```sh
curl 'http://127.0.0.1:8000/api/forum/posts/' \
  -H "Authorization: Bearer $ACCESS_TOKEN" \
  -H 'Content-Type: application/json' \
  --data '{"title":"An example post","content":"Hello from the API."}'
```

The server sets the author from the authenticated account when you create a
post or comment. To find the new post's ID, fetch the post list. Validation
errors return `400 Bad Request` with details in the response body.
