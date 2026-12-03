# Subra Products API - Integration guide

[Български](README.md) · [Changelog](CHANGELOG.en.md)

> **Version:** 1.2  
> **Last updated:** 19 November 2026

---

## Contents

1. [Quick start](#1-quick-start)
2. [Postman setup](#2-postman-setup)
3. [Authentication](#3-authentication)
4. [Workflow](#4-workflow)
5. [Categories](#5-categories)
6. [API endpoints](#6-api-endpoints)
   - [Create a product](#61-create-a-product)
   - [Update a product](#62-update-a-product)
   - [Delete a product](#63-delete-a-product)
   - [Get a product](#64-get-a-product)
   - [List products](#65-list-products)
   - [Bulk operations](#66-bulk-operations)
   - [Review submissions](#67-review-submissions)
   - [Approved catalog](#68-approved-catalog)
   - [Partner orders](#69-partner-orders)
7. [Product fields](#7-product-fields)
8. [Error handling](#8-error-handling)
9. [Limits and rules](#9-limits-and-rules)
10. [cURL examples](#10-curl-examples)
11. [FAQ](#11-faq)
12. [Support](#12-support)

---

## 1. Quick start

### 1.1 What the Subra Products API is

A REST API for adding and managing products in the Subra system. The API supports:

- Creating, reading, updating, and deleting products (CRUD)
- A list and status of the current client's own products
- Review submissions and status counts
- Bulk create and update
- Fast price and stock updates, without a new approval
- Reading orders that customers already placed in the store
- An export of the approved catalog: the list is a short summary, and the description and leaflet are on a separate URL for one product
- Idempotent creates

### 1.2 Base URLs

| Service | URL |
|---------|-----|
| Main API | `https://api.subra.bg` |
| Categories | `https://id.subra.bg/categories` |

### 1.3 Tokens

An administrator issues every token. Each token carries specific permissions, such as `GET:/api/v1/products` or `POST:/api/v1/product-submissions`. A missing permission returns `403`.

- `main_api_token` — products and submissions on `api.subra.bg`
- `approved_products_key` — the whole approved catalog at `GET /export/approved-products` and `GET /export/approved-products/{id}`
- a client token on `GET /api/v1/approved-products` returns only that client's approved products

Categories at `https://id.subra.bg/categories` are public and do not require a token. There is no separate sandbox: requests go to these production URLs. A new product stays `pending` until it is approved.

---

## 2. Postman setup

### 2.1 Install

1. Install [Postman](https://www.postman.com/downloads/)
2. Download these files from this repository:
   - `Subra-Products-API.postman_collection.json`
   - `Subra-Products-API.postman_environment.json`

### 2.2 Import

1. **Import** → select both `.json` files
2. Choose the **"Subra API Environment"** environment from the dropdown in the top-right corner
3. Click the eye icon (👁️) and set:
   - `main_api_token` — your product token
   - `approved_products_key` — the approved-catalog key, if you use that feed

### 2.3 Requests in the collection

| # | Request | Description |
|---|---------|-------------|
| 1 | **Get Categories** | Fetches the category list |
| 2 | **Get Category By Id** | Details for one category |
| 3 | **List Products** | Product list with pagination |
| 4 | **Create Product With Full Payload** | Creates a product with every field |
| 5 | **Negative Test - Invalid Category** | Test with an invalid category |

> Postman stores `category_id` and `category_name` from request 1 and uses them in request 4.

---

## 3. Authentication

Every request needs a bearer token in the Authorization header:

```http
Authorization: Bearer <your_token>
```

---

## 4. Workflow

A partner uploads products, keeps their stock current, and reads orders that customers have already placed in the store. A partner does not create orders.

![Partner flow](partner-flow.png)

### 4.1 Creating a new product

1. Load a leaf category from `GET https://id.subra.bg/categories`.
2. Create the product with `POST /api/v1/products` or `POST /api/v1/products/bulk`.
3. The API assigns a unique `partnerTag` in the form `p{userId}-{12 hex}`. A tag sent by the client is ignored.
4. The product stays `pending` until an administrator approves it.
5. After approval the store imports it and uses the tag to recognize orders.

### 4.2 Updating stock

Send the absolute quantity on hand, not a delta from the previous value:

```http
POST /api/v1/products/bulk/stock-price
```

`quantity: 0` means the product is out of stock. It does not delete the product. The status stays `approved`. The store reads `GET /export/approved-products?updated_since=...` and picks up the change within about 10 minutes. For a daily sync, send the changed rows every 10–15 minutes.

### 4.3 Reading orders

Customers place orders on `https://subra.bg`. The partner reads them with a token that includes the `orders:read` scope:

```http
GET https://subra.bg/api/partner/orders
Authorization: Bearer <main_api_token>
```

The response contains only orders whose partner products all belong to this partner. An order that mixes two partners is left unmarked and is not returned.

---

## 5. Categories

### 5.1 Get all categories

```http
GET https://id.subra.bg/categories
```

**Example response:**

```json
[
  { "id": 3, "name": "Болкоуспокояващи" },
  { "id": 35, "name": "Витамини и минерали" },
  { "id": 87, "name": "Козметика" }
]
```

Category names in the live catalog are returned in Bulgarian.

### 5.2 Get one category

```http
GET https://id.subra.bg/categories?id={category_id}
```

A product can be assigned only to a leaf category (`isLeaf: true`). If `categoryId` or any value in `categoryIds` is a parent category, the request returns **400**.

---

## 6. API endpoints

### 6.1 Create a product

```http
POST /api/v1/products
Content-Type: application/json
Authorization: Bearer <main_api_token>
Idempotency-Key: c3b6d2f1-7b5a-4f8b-9d2a-1f2e3d4c5b6a  # Optional
```

**Example body:**

```json
{
  "title": "Advanced Retinol Serum/ Серум за красива кожа х 30 ml",
  "brand": "Example Brand",
  "categoryId": 35,
  "categoryIds": [35, 87],
  "currencyId": 1,
  "price": "8.66",
  "oldPrice": "12.90",
  "basePrice": "7.20",
  "contragentItemCode": "ART-100245",
  "quantity": 56,
  "barcode": "3800123456789",
  "babh": "BG202600123",
  "slug": "advanced-retinol-serum-30ml",
  "text": "Висококачествен серум за красива кожа с ретинол.",
  "leaflet": "Нанасяйте вечер на чисто лице.",
  "searchWords": "ретинол серум кожа грижа",
  "metaTitle": "Advanced Retinol Serum - 30ml",
  "metaKeywords": "ретинол, серум, кожа, грижа",
  "metaDescription": "Висококачествен серум с ретинол за красива кожа.",
  "i18nForeignKey": 1001,
  "i18nLocale": "bg-BG",
  "itemWeight": 0.150,
  "itemHeight": 12.5,
  "itemWidth": 4.2,
  "itemLength": 4.2,
  "itemVolume": 0.22,
  "itemWeightUnit": "kg",
  "itemVolumeUnit": "l",
  "isNew": true,
  "isBestseller": false,
  "isByPrescription": false,
  "inPromotion": true,
  "visibility": 1,
  "activationDate": "2025-03-24T10:00:00+00:00",
  "image1": "https://example.com/product-1.jpg",
  "image2": "https://example.com/product-2.jpg"
}
```

**Success response (201):**

```json
{
  "id": 12345,
  "title": "Advanced Retinol Serum...",
  "categoryId": 35,
  "price": "8.66",
  "quantity": 56,
  "partnerTag": "p42-a1b2c3d4e5f6",
  "updatedAt": "2026-10-29T14:00:00+00:00"
}
```

A new product waits for approval. Read the review status from `GET /api/v1/product-submissions`. `partnerTag` is generated by the server and is not accepted from the client.

### 6.2 Update a product

```http
PATCH /api/v1/products/{id}
Content-Type: application/json
Authorization: Bearer <main_api_token>
```

**Example body (only the fields that change):**

```json
{
  "price": "9.99",
  "quantity": 100,
  "inPromotion": true
}
```

**Alternative (POST with a method override):**

```http
POST /api/v1/products/{id}
Content-Type: multipart/form-data
X-HTTP-Method-Override: PATCH
# or _method=PATCH as a form field
```

### 6.3 Delete a product

```http
DELETE /api/v1/products/{id}
Authorization: Bearer <main_api_token>
```

### 6.4 Get a product

```http
GET /api/v1/products/{id}
Authorization: Bearer <main_api_token>
Accept: application/ld+json
```

The response includes the product, including `partnerTag`, `quantity`, and `updatedAt`. The review status is on the submissions. A client can update or delete only a product that the same client submitted.

### 6.5 List products

```http
GET /api/v1/products?page=1&itemsPerPage=30
Authorization: Bearer <main_api_token>
Accept: application/ld+json
```

The list contains only products submitted by the token's user. Products are in `hydra:member`, and the total count is in `hydra:totalItems`. Every product includes `partnerTag`.

**Query parameters:**

- `page` — page number, starting at 1
- `itemsPerPage` — page size (default 30)

### 6.6 Bulk operations

#### 6.6.1 Bulk create

```http
POST /api/v1/products/bulk
Content-Type: application/json
Authorization: Bearer <main_api_token>
```

```json
{
  "items": [
    {
      "title": "Продукт 1",
      "brand": "Example Brand",
      "categoryId": 35,
      "price": "10.00",
      "quantity": 50
    },
    {
      "title": "Продукт 2",
      "categoryId": 87,
      "price": "25.00",
      "barcode": "3800123456790"
    }
  ]
}
```

**Response:**

```json
{
  "created": 2,
  "failed": 0,
  "items": [
    { "success": true, "id": 12346, "title": "Product 1", "partnerTag": "p42-a1b2c3d4e5f6" },
    { "success": true, "id": 12347, "title": "Product 2", "partnerTag": "p42-b7c8d9e0f1a2" }
  ]
}
```

> **Important:** Partial success is supported. If one product fails, the others are still created.

#### 6.6.2 Bulk update

```http
PATCH /api/v1/products/bulk
Content-Type: application/json
Authorization: Bearer <main_api_token>
```

```json
{
  "items": [
    {
      "id": 12346,
      "price": "11.00",
      "quantity": 60
    },
    {
      "id": 12347,
      "brand": "Example Brand",
      "price": "26.00",
      "inPromotion": true
    }
  ]
}
```

#### 6.6.3 Bulk price and stock update

```http
POST /api/v1/products/bulk/stock-price
Content-Type: application/json
Authorization: Bearer <main_api_token>
```

```json
{
  "effectiveAt": "2025-04-01T00:00:00+00:00",
  "items": [
    {
      "id": 12346,
      "price": "9.99",
      "oldPrice": "12.99",
      "quantity": 100,
      "inPromotion": true,
      "visibility": 1
    },
    {
      "id": 12347,
      "price": "29.99",
      "quantity": 0,
      "visibility": 0
    }
  ]
}
```

**Supported fields:** `id`, `price`, `oldPrice`, `quantity`, `inPromotion`, `visibility`, `currencyId`. A product is identified only by the `id` returned by the API.

`quantity` is the absolute stock on hand. `0` means the product is out of stock and does not delete it. The request does not send an approved product back to `pending`. The store updates the quantity within about 10 minutes. Send the changed rows every 10–15 minutes.

### 6.7 Review submissions

These endpoints are not in the OpenAPI document at `/api/v1/docs`. The token needs permission for the exact path, for example `GET:/api/v1/product-submissions`. The list and the stats contain only the current client's submissions.

#### 6.7.1 Create a submission

```http
POST /api/v1/product-submissions
Content-Type: application/json
Authorization: Bearer <main_api_token>
```

```json
{
  "product": {
    "title": "Test product",
    "barcode": "3800123456789",
    "price": "10.00",
    "quantity": 50,
    "categoryId": 35
  }
}
```

If a product with the same `barcode` already exists, the submission updates that product. If that product already has a pending submission, the response is `409`.

**Success response (201):**

```json
{
  "message": "Product submitted for review",
  "submission": {
    "id": 15,
    "status": "pending",
    "submittedAt": "2026-10-26 12:00:00",
    "productId": 12345,
    "title": "Test product",
    "barcode": "3800123456789",
    "babh": null,
    "isUpdate": false
  }
}
```

#### 6.7.2 List the client's submissions

```http
GET /api/v1/product-submissions
Authorization: Bearer <main_api_token>
```

```json
{
  "submissions": [
    {
      "id": 15,
      "status": "changes_requested",
      "submittedAt": "2026-10-26 12:00:00",
      "reviewedAt": "2026-10-26 13:00:00",
      "rejectionReason": null,
      "changeRequest": "Add a leaflet.",
      "product": {
        "id": 12345,
        "title": "Test product",
        "barcode": "3800123456789",
        "babh": null,
        "price": "10.00",
        "quantity": 50,
        "visibility": 1
      },
      "changes": null,
      "isUpdate": false
    }
  ]
}
```

`rejectionReason` is set when a submission is rejected. `changeRequest` is set when an administrator asks for a correction. `changes` describes the differences when the submission updates an existing product.

#### 6.7.3 Stats

```http
GET /api/v1/product-submissions/stats
Authorization: Bearer <main_api_token>
```

```json
{
  "stats": {
    "pending": 2,
    "approved": 10,
    "rejected": 1,
    "changes_requested": 1,
    "total": 14
  }
}
```

### 6.8 Approved catalog

There are two ways to read it, and the response shape is the same.

| Who reads | URL | Key |
|-----------|-----|-----|
| The store, the whole catalog | `GET /export/approved-products` | `approved_products_key` |
| A client, only that client's approved products | `GET /api/v1/approved-products` | `main_api_token` |

Send the shared key as `X-Approved-Products-Key`, `X-Api-Key`, `Authorization: Bearer`, or the `key` query parameter. Send the client token as `Authorization: Bearer`.

```http
GET /export/approved-products?limit=100&updated_since=2026-11-19T08:00:00Z
X-Approved-Products-Key: <approved_products_key>
If-None-Match: "<etag from the previous response>"
```

The list is `"view": "summary"`. One product is `"view": "full"`:

```http
GET /export/approved-products/62
X-Approved-Products-Key: <approved_products_key>
```

With a client token the same two levels are `GET /api/v1/approved-products` and `GET /api/v1/approved-products/62`.

**Query parameters:**

- `limit` — from 1 to 500, default 100
- `cursor` — `id` of the last product from the previous page; the next request uses `next_cursor`
- `updated_since` — ISO 8601 timestamp. With it, the response also includes `removed`: ids that are no longer in the catalog
- `since_revision` — revision from the previous response. Returns changes after it and does not depend on the clock
- `until_revision` — the upper bound from the first page. Send it again on every later page of the same pull
- `removed_cursor` — `id` of the last removed id; the next request uses `removed_next_cursor`
- `category_id` — filter by category
- `include_hidden=1` — include products whose `visibility` is 0
- `stock` — `all`, `in_stock`, or `out_of_stock`

```json
{
  "ok": true,
  "view": "summary",
  "items": [],
  "removed": [],
  "limit": 100,
  "cursor": 0,
  "next_cursor": null,
  "has_more": false,
  "removed_cursor": 0,
  "removed_next_cursor": null,
  "removed_has_more": false,
  "revision": 1200,
  "filters": {
    "status": "approved",
    "updated_since": null,
    "category_id": null,
    "include_hidden": false,
    "stock": "in_stock"
  }
}
```

Each item includes `id`, `partner_tag`, `title`, `brand`, `slug`, `barcode`, `contragent_item_code`, `price`, `old_price`, `base_price`, `quantity`, `visibility`, `category_id`, `category_ids`, `images`, `flags`, `created_at`, and `updated_at`. `base_price` and `contragent_item_code` are optional and may be `null`.

`description`, `leaflet`, `search_words`, and the meta fields are only on the detail resource. When the result is unchanged, a request with the same `If-None-Match` receives `304` and an empty body. The response is kept for 45 seconds. `updated_since` is the time of the last successful pull. When it is set, remove every id in `removed` from the store: the product was rejected or hidden. A full pull without `updated_since` returns an empty `removed` and is not a delete list. A pending product is not included in `removed`. When `removed_has_more` is `true`, continue with `removed_cursor`.

`revision` is the catalog sequence at the time of the response. The next pull sends that value as `since_revision`. While `has_more` or `removed_has_more` is `true`, repeat the same `since_revision` and the `until_revision` from the first page. After the last page, store `revision`. With `since_revision`, `removed` also includes a deleted product. A change from before this version is caught by one full pull.

### 6.9 Partner orders

Customers create orders in the store. This endpoint only reads them. The token is the same API token, and it must include the `orders:read` scope.

```http
GET https://subra.bg/api/partner/orders
GET https://subra.bg/api/partner/orders/{id}
Authorization: Bearer <main_api_token>
```

Alternative header: `X-Api-Token: <main_api_token>`.

**Query parameters for the list:**

| Parameter | Default | Description |
|-----------|---------|-------------|
| `page` | 1 | Page number |
| `per_page` | 50 | Up to 100 |
| `since` | — | Only orders from this date, format `YYYY-MM-DD` |

**List:**
```json
{
  "partner": { "id": 42, "company": "Example Partner", "email": "partner@example.com" },
  "page": 1,
  "perPage": 50,
  "total": 1,
  "orders": [
    {
      "id": 90001,
      "status": 1,
      "statusLabel": "Нова",
      "createdAt": "2026-10-29 10:15:00",
      "updatedAt": "2026-10-29 10:15:00",
      "email": "customer@example.com",
      "phone": "+359888000000",
      "isPaid": false,
      "currency": "EUR",
      "subtotal": 19.98,
      "shippingCost": 4.00,
      "discount": 0,
      "total": 23.98,
      "lines": [
        {
          "productId": 55001,
          "name": "Test product",
          "partnerTag": "p42-a1b2c3d4e5f6",
          "quantity": 2,
          "price": 9.99
        }
      ]
    }
  ]
}
```

A single order is returned as `{ "partner": {}, "order": {} }`. Match a line by `partnerTag`. Status labels are returned in Bulgarian.

The list contains only orders whose partner products all belong to this partner. An order that mixes two partners is not returned. Untagged Subra products do not make the order belong to someone else.

| Code | Meaning |
|------|---------|
| 401 | Missing, invalid, or revoked token |
| 403 | The token does not include `orders:read` |
| 404 | The order does not belong to this partner |
| 405 | Only GET is allowed |

---

## 7. Product fields

### 7.1 Required fields

| Field | Type | Description |
|-------|------|-------------|
| `title` | string | Product name |
| `price` | string | Price as text, for example `"8.66"` |
| `categoryId` | integer | Id of a leaf category from `/categories` |

### 7.2 Optional fields

| Field | Type | Description | Example |
|-------|------|-------------|---------|
| `brand` | string | Brand, up to 255 characters | `"Example Brand"` |
| `categoryIds` | array | Additional categories | `[35, 87]` |
| `currencyId` | integer | Currency (default 1 = BGN) | `1` |
| `oldPrice` | string | Previous price | `"14.90"` |
| `basePrice` | string | Base price, separate from the selling `price` | `"7.20"` |
| `contragentItemCode` | string | The counterparty's item code, up to 128 characters | `"ART-100245"` |
| `quantity` | integer | Stock quantity | `56` |
| `barcode` | string | Barcode | `"3800123456789"` |
| `babh` | string | Bulgarian Food Safety Agency (BABH) number | `"BG202600123"` |
| `slug` | string | URL-friendly name | `"testov-produkt"` |
| `text` | string | Description | `"Short description..."` |
| `leaflet` | string | Patient information leaflet | `"How to take the product..."` |
| `searchWords` | string | Search keywords | `"product test api"` |
| `metaTitle` | string | Meta title | `"Test product"` |
| `metaKeywords` | string | Meta keywords | `"test, api"` |
| `metaDescription` | string | Meta description | `"Example..."` |
| `i18nForeignKey` | integer | Translation group id | `1001` |
| `i18nLocale` | string | Locale | `"bg-BG"` |
| `itemWeight` | float | Weight | `0.250` |
| `itemHeight` | float | Height | `12.5` |
| `itemWidth` | float | Width | `4.2` |
| `itemLength` | float | Length | `4.2` |
| `itemVolume` | float | Volume | `0.15` |
| `itemWeightUnit` | string | Weight unit | `"kg"` |
| `itemVolumeUnit` | string | Volume unit | `"l"` |
| `isNew` | boolean | New product | `true` |
| `isBestseller` | boolean | Bestseller | `false` |
| `isByPrescription` | boolean | Prescription only | `false` |
| `inPromotion` | boolean | On promotion | `false` |
| `visibility` | integer | 0 = hidden, 1 = visible | `1` |
| `activationDate` | string | ISO 8601 date | `"2025-03-24T10:00:00+00:00"` |
| `image1` - `image5` | string | Image URL | `"https://..."` |

### 7.3 Read-only fields

| Field | Type | Description |
|-------|------|-------------|
| `id` | integer | The identifier used later for stock updates |
| `partnerTag` | string | Generated by the server as `p{userId}-{12 hex}`. A tag sent by the client is ignored |

---

## 8. Error handling

### 8.1 HTTP status codes

| Code | Description |
|------|-------------|
| 200 | Successful request |
| 201 | Created |
| 204 | Deleted |
| 400 | Invalid data |
| 401 | Missing or invalid token |
| 403 | Not allowed |
| 404 | Product does not exist |
| 409 | Conflict (idempotency) |
| 422 | Validation errors |
| 500 | Internal error |

### 8.2 Invalid or parent category (400)

Missing category:

```json
{
  "ok": false,
  "error": "Invalid category id(s): 999999. Use GET /categories to fetch a valid category id.",
  "request_id": "8f3c1a2b4d5e6f708192a3b4c5d6e7f8",
  "status": 400,
  "violations": [
    {
      "field": "",
      "message": "Invalid category id(s): 999999. Use GET /categories to fetch a valid category id.",
      "code": null
    }
  ]
}
```

Parent category:

```json
{
  "ok": false,
  "error": "categoryId \"35\" is a parent category (isLeaf: false). Products can only use a leaf category.",
  "request_id": "8f3c1a2b4d5e6f708192a3b4c5d6e7f8",
  "status": 400,
  "violations": [
    {
      "field": "",
      "message": "categoryId \"35\" is a parent category (isLeaf: false). Products can only use a leaf category.",
      "code": null
    }
  ]
}
```

### 8.3 Validation errors (422)

```json
{
  "ok": false,
  "error": "Validation failed.",
  "request_id": "8f3c1a2b4d5e6f708192a3b4c5d6e7f8",
  "status": 422,
  "violations": [
    {
      "field": "images",
      "message": "Максимум 5 снимки за продукт.",
      "code": null
    }
  ]
}
```

---

## 9. Limits and rules

### 9.1 Images

- At most 5 images (`image1` through `image5`)
- Send them as URLs (`https://...`)
- File uploads are not supported

### 9.2 Prices

- Prices are **strings**, not numbers
- Correct: `"8.66"`
- Incorrect: `8.66`

### 9.3 Dates

- Format: **ISO 8601**
- Example: `"2025-03-24T10:00:00+00:00"`

### 9.4 Idempotency

Send this header when creating a product and when submitting a product for review:

```http
Idempotency-Key: c3b6d2f1-7b5a-4f8b-9d2a-1f2e3d4c5b6a
```

- The same key and the same payload return the same product or the same submission. A repeated submission includes `"replayed": true`
- The same key and a different payload return `409 Conflict`

### 9.5 Request id and limits

Every response on `/api` and on `/export/approved-products` includes the `X-Request-ID` header. If you send one, the server returns the same value. If you omit it, the server creates one. On an error the same value is also in the body as `request_id`.

```http
GET /api/v1/requests/<X-Request-ID>
Authorization: Bearer <main_api_token>
```

The response shows the time, path, method, status, and `rate_limited`. Another client's id returns `404`.

Every response that has a limit includes `X-RateLimit-Limit` and `X-RateLimit-Remaining` for the tighter window. `429` means that limit is exhausted. The body is `{ "ok": false, "error": "...", "limit": 120, "window": "minute" }` and includes `Retry-After` and `X-Request-ID`.

| Caller | Per minute | Per hour |
|--------|------------|----------|
| Shared catalog key | 120 requests | 3000 requests |
| Client token | the limit set on that token | the limit set on that token |

### 9.6 Product statuses

| Status | Description |
|--------|-------------|
| `pending` | Waiting for approval |
| `approved` | Approved, and visible when `visibility` is 1 |
| `rejected` | Rejected |
| `changes_requested` | Returned for correction |

---

## 10. cURL examples

### Create a product

```bash
curl -X POST https://api.subra.bg/api/v1/products \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -H "Idempotency-Key: $(uuidgen)" \
  -d '{
    "title": "Test product",
    "categoryId": 35,
    "price": "10.00",
    "quantity": 50
  }'
```

### Update a price

```bash
curl -X PATCH https://api.subra.bg/api/v1/products/12345 \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{"price": "9.99", "quantity": 100}'
```

### Bulk stock update

```bash
curl -X POST https://api.subra.bg/api/v1/products/bulk/stock-price \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer <token>" \
  -d '{
    "items": [
      {"id": 12345, "price": "9.99", "quantity": 100},
      {"id": 12346, "price": "19.99", "quantity": 0}
    ]
  }'
```

### Approved catalog

```bash
curl "https://api.subra.bg/export/approved-products?limit=100&updated_since=2026-11-19T08:00:00Z" \
  -H "X-Approved-Products-Key: <approved_products_key>" \
  -H 'If-None-Match: "<etag>"'

curl "https://api.subra.bg/export/approved-products/62" \
  -H "X-Approved-Products-Key: <approved_products_key>"
```

`304` means the body from the previous response is still valid. With a client token the same list is `GET /api/v1/approved-products` and contains only that client's products.

### Partner orders

```bash
curl "https://subra.bg/api/partner/orders?page=1&per_page=50&since=2026-10-01" \
  -H "Authorization: Bearer <token>"
```

---

## 11. FAQ

**Q: When does a product become visible in the store?**  
A: After an administrator approves it and `visibility` is `1`.

**Q: Can I upload images directly?**  
A: No. Images must already be available at an external URL. Send only the links.

**Q: How do I list my products?**  
A: `GET /api/v1/products?page=1&itemsPerPage=30`. The response contains only your products.

**Q: How do I pull the approved catalog?**  
A: The store uses `GET /export/approved-products` with `approved_products_key`. A client uses `GET /api/v1/approved-products` with its own token and sees only its own approved products. Both lists are `view: summary`. The description and leaflet are on `GET .../{id}` (`view: full`). For a repeat pull, send `updated_since` and `If-None-Match`. An unchanged result returns `304`.

**Q: Can I use my own ids?**  
A: No. After creation, use the `id` returned by the API. There is no `erpId` field.

**Q: Where do I send the brand?**  
A: In the `brand` field on create, update, and bulk operations.

**Q: How do I check a product's status?**  
A: `GET /api/v1/product-submissions`. The rejection reason and the requested correction are there. The counts are in `GET /api/v1/product-submissions/stats`.

**Q: How do I update stock?**  
A: `POST /api/v1/products/bulk/stock-price` with an absolute `quantity` and the `id` from creation. `0` means out of stock. An approved product does not go through review again.

**Q: Can I create orders?**  
A: No. Customers place orders in the store. With a token that includes `orders:read`, read them from `GET https://subra.bg/api/partner/orders`.

**Q: What is idempotency and why do I need it?**  
A: It prevents duplicates when the network fails. The same `Idempotency-Key` with the same data always returns the same result.

---

## 12. Support

For problems or questions:

- Contact the system administrator
- GitHub: https://github.com/subra-bakalov/api-subra-docs

---

*Documentation updated: 19 November 2026*
