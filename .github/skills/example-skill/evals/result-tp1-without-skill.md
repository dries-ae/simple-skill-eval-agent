# Test Prompt Result

## Metadata
- **Test Prompt:** "Create a requirement document for the Create Order endpoint. The Order entity has these properties: Id (Guid, server-generated), CustomerId (Guid, required, references Customer), OrderDate (DateTime, server-generated to UtcNow), TotalAmount (decimal, required, must be > 0), Status (string, defaults to 'Pending', max 50 chars), and ShippingAddress (string, required, max 200 chars). Only administrators can create orders. The CustomerId must reference an existing Customer entity which already exists in the codebase."
- **Mode:** Without Skill
- **Skill selected:** `none`
- **Skill applied:** `N/A`
- **Generated at:** April 1, 2026

## Generated Output

# Requirement Document: Create Order Endpoint

## 1. Overview

This document describes the requirements for the **Create Order** API endpoint. This endpoint allows administrators to create new orders in the system.

## 2. Endpoint Definition

| Property       | Value                  |
|----------------|------------------------|
| **Method**     | POST                   |
| **Route**      | `/api/orders`          |
| **Auth**       | Required (Administrator role) |
| **Content-Type** | `application/json`   |

## 3. Authorization

- Only users with the **Administrator** role are permitted to invoke this endpoint.
- Unauthenticated requests must receive a `401 Unauthorized` response.
- Authenticated users without the Administrator role must receive a `403 Forbidden` response.

## 4. Order Entity

| Property          | Type       | Required | Description                                                            |
|-------------------|------------|----------|------------------------------------------------------------------------|
| `Id`              | `Guid`    | No (server-generated) | Unique identifier for the order. Generated server-side on creation. |
| `CustomerId`      | `Guid`    | Yes      | References an existing `Customer` entity. Must be a valid, existing Customer ID. |
| `OrderDate`       | `DateTime`| No (server-generated) | Timestamp of order creation. Set server-side to `DateTime.UtcNow`.  |
| `TotalAmount`     | `decimal`  | Yes      | Total monetary amount of the order. Must be greater than 0.           |
| `Status`          | `string`   | No (defaults to `"Pending"`) | Current status of the order. Maximum length: 50 characters. |
| `ShippingAddress` | `string`   | Yes      | Delivery address for the order. Maximum length: 200 characters.       |

## 5. Request Body

The client sends a JSON object with the following writable fields:

```json
{
  "customerId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "totalAmount": 149.99,
  "status": "Pending",
  "shippingAddress": "123 Main Street, Springfield, IL 62704"
}
```

### Field Rules

| Field              | Rule                                                                 |
|--------------------|----------------------------------------------------------------------|
| `customerId`       | Required. Must be a valid GUID referencing an existing Customer.     |
| `totalAmount`      | Required. Must be a decimal value greater than 0.                    |
| `status`           | Optional. Defaults to `"Pending"` if not provided. Max 50 characters.|
| `shippingAddress`  | Required. Non-empty string. Max 200 characters.                      |

> **Note:** `id` and `orderDate` must NOT be provided in the request body. They are generated server-side. If provided, they should be ignored or the request should be rejected.

## 6. Validation Rules

The following validations must be performed before persisting the order:

1. **CustomerId is required** — return `400 Bad Request` if missing or empty GUID.
2. **CustomerId must reference an existing Customer** — return `400 Bad Request` (or `422 Unprocessable Entity`) if the referenced Customer does not exist.
3. **TotalAmount is required** — return `400 Bad Request` if missing.
4. **TotalAmount must be greater than 0** — return `400 Bad Request` if value is ≤ 0.
5. **ShippingAddress is required** — return `400 Bad Request` if missing or empty.
6. **ShippingAddress max length** — return `400 Bad Request` if longer than 200 characters.
7. **Status max length** — return `400 Bad Request` if provided and longer than 50 characters.

## 7. Server-Generated Fields

Upon successful validation, the server must:

1. Generate a new `Guid` for the `Id` field.
2. Set `OrderDate` to `DateTime.UtcNow`.
3. Set `Status` to `"Pending"` if not provided in the request.

## 8. Response

### 8.1 Success — `201 Created`

On successful creation, the endpoint returns:

- **Status Code:** `201 Created`
- **Location Header:** `/api/orders/{id}` (URI of the newly created resource)
- **Body:** The full Order object including server-generated fields.

```json
{
  "id": "a1b2c3d4-e5f6-7890-abcd-ef1234567890",
  "customerId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "orderDate": "2026-04-01T12:00:00Z",
  "totalAmount": 149.99,
  "status": "Pending",
  "shippingAddress": "123 Main Street, Springfield, IL 62704"
}
```

### 8.2 Error Responses

| Status Code | Condition                                                  |
|-------------|-------------------------------------------------------------|
| `400`       | Validation failure (missing/invalid fields)                 |
| `401`       | Request is not authenticated                                |
| `403`       | Authenticated user does not have the Administrator role     |
| `422`       | CustomerId does not reference an existing Customer (alternative to 400) |
| `500`       | Unexpected server error                                     |

### 8.3 Error Response Body Format

```json
{
  "type": "https://tools.ietf.org/html/rfc7231#section-6.5.1",
  "title": "Bad Request",
  "status": 400,
  "errors": {
    "TotalAmount": ["TotalAmount must be greater than 0."],
    "ShippingAddress": ["ShippingAddress is required."]
  }
}
```

## 9. Business Rules Summary

| # | Rule                                                                 |
|---|----------------------------------------------------------------------|
| 1 | Only administrators can create orders.                               |
| 2 | `Id` is server-generated (new GUID).                                 |
| 3 | `OrderDate` is server-generated (`DateTime.UtcNow`).                |
| 4 | `CustomerId` must reference an existing Customer entity.             |
| 5 | `TotalAmount` must be greater than 0.                                |
| 6 | `Status` defaults to `"Pending"` if not provided.                   |
| 7 | `Status` has a maximum length of 50 characters.                     |
| 8 | `ShippingAddress` is required and has a maximum length of 200 chars. |

## 10. Dependencies

- **Customer entity** — must already exist in the system. The `CustomerId` foreign key references the `Customer` table/entity.

## 11. Non-Functional Requirements

- The endpoint should return responses within acceptable latency thresholds (< 500ms under normal load).
- All inputs must be sanitized to prevent injection attacks.
- The operation should be idempotent-safe: repeated calls with the same payload create separate orders (POST is not idempotent by nature).
