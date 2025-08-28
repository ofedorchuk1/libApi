# Designing a REST API: Library Catalogue

## 1. Functional and Non-Functional Requirements

### Functional
- CRUD operations for **Books**, **Authors**, **Categories**.
- Support many-to-many relations:
    - Book ⇄ Author (with author position).
    - Book ⇄ Category.
- Search and filters:
    - Books filtered by `q` (title/description), `author_id(s)`, `category_id(s)`, `language`, `isbn`, `publication_date` range.
- Pagination for all collection endpoints.
- HATEOAS links for navigation between resources.
- Error handling with clear messages.
- Authentication with **JWT Bearer tokens**.

### Non-Functional
- **Versioning**: prefix `/v1`.
- **Caching**: `ETag`, `Cache-Control`, `Last-Modified` headers.
- **Performance**: pagination, selective field projection (`fields`).
- **Concurrency**: optimistic locking with `If-Match`.
- **Idempotency**: `POST` supports `Idempotency-Key`.
- **Security**: HTTPS, rate limiting headers.

---

## 2. Model Description (Entities)

### Book
- `id` (UUID, pk)
- `title`, `subtitle`, `description`
- `isbn10`, `isbn13` (unique)
- `language` (ISO 639-1)
- `publication_date` (date), `page_count` (int)
- `cover_url`
- Relations: `authors[]`, `categories[]`
- `created_at`, `updated_at`

### Author
- `id` (UUID, pk)
- `full_name`, `bio`
- `birth_date`, `death_date`, `website`
- Relation: books[] (via BookAuthor)
- `created_at`, `updated_at`

### Category
- `id` (UUID, pk)
- `name`, `slug` (unique), `description`
- `parent_id` (nullable, for tree hierarchy)
- Relation: books[]
- `created_at`, `updated_at`

### BookAuthor (pivot)
- `book_id`, `author_id` (composite pk)
- `position` (int) – order of authors

---

## 3. Operations Description

### Books
- **GET /v1/books** – list books with filters + pagination
    - 200 OK with JSON (includes `_links` for HATEOAS)
    - 304 Not Modified (if `If-None-Match` matches `ETag`)
- **POST /v1/books** – create book (role: librarian/admin)
    - 201 Created with `Location` header
    - Errors: 400, 401, 403, 409, 422
- **GET /v1/books/{id}** – get book details
    - 200 OK, 404 Not Found
- **PUT/PATCH /v1/books/{id}** – update book
    - 200 OK, 401/403, 404, 412 Precondition Failed (wrong `ETag`)
- **DELETE /v1/books/{id}**
    - 204 No Content, 404 Not Found

### Authors
- **GET /v1/authors** (with pagination/filter by `q`)
- **POST /v1/authors**
- **GET /v1/authors/{id}**, **PATCH**, **DELETE**
- **GET /v1/authors/{id}/books** – list author’s books

### Categories
- **GET /v1/categories** (option `tree=true` for hierarchy)
- **POST /v1/categories**
- **GET /v1/categories/{id}**, **PATCH**, **DELETE**
- **GET /v1/categories/{id}/books** – list books in category

---

## 4. Status Codes

- **200 OK** – successful GET/PUT/PATCH
- **201 Created** – new resource created
- **204 No Content** – resource deleted
- **304 Not Modified** – caching, `ETag` matched
- **400 Bad Request** – invalid query parameters
- **401 Unauthorized** – no/invalid JWT
- **403 Forbidden** – insufficient role
- **404 Not Found** – resource missing
- **409 Conflict** – unique violation (e.g. ISBN)
- **412 Precondition Failed** – `If-Match` failed (optimistic locking)
- **422 Unprocessable Entity** – validation errors

---

## 5. Richardson Maturity Model

- **Level 1** – resources: `/books`, `/authors`, `/categories`
- **Level 2** – HTTP methods mapped correctly: GET/POST/PUT/PATCH/DELETE
- **Level 3** – HATEOAS: responses include `_links.self`, `_links.next`, `_links.prev`, etc.

---

## 6. Authentication

- JWT Bearer tokens: `Authorization: Bearer <token>`
- Payload example:
```json
{
  "sub": "user-123",
  "role": "librarian",
  "iat": 1730000000,
  "exp": 1730000900
}
```
---

## 7. Pagination
- Parameters: page, per_page (default 20, max 100)

- Response includes:
``` json
"meta": { "page":1, "per_page":20, "total":123, "pages":7 },
"_links": { "self":"...","next":"...","prev":"..." }
```

---

## 8. Caching

- **GET** endpoints:
  - Cache-Control: public, max-age=60
  - ETag, Last-Modified
  - Clients use If-None-Match / If-Modified-Since → 304 Not Modified
- **POST/PUT/PATCH/DELETE** invalidate cache
---
## 9. Example Response

**GET /v1/books?q=javascript&page=1&per_page=2**
```json
{
  "data":[
    {
      "id":"b-1",
      "title":"JavaScript: The Definitive Guide",
      "authors":[{"id":"a-1","full_name":"David Flanagan"}],
      "categories":[{"id":"c-1","name":"Programming"}],
      "_links":{
        "self":"/v1/books/b-1",
        "authors":"/v1/books/b-1/authors",
        "categories":"/v1/books/b-1/categories"
      }
    }
  ],
  "meta":{"page":1,"per_page":2,"total":37,"pages":19},
  "_links":{
    "self":"/v1/books?q=javascript&page=1&per_page=2",
    "next":"/v1/books?q=javascript&page=2&per_page=2",
    "prev":null
  }
}
```

