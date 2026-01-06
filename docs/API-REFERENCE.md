# Lemon Squeezy API Reference

This document provides API details relevant to the Lemon Squeezy Claude Skills.

---

## API Overview

**Base URL:** `https://api.lemonsqueezy.com/v1`
**Format:** JSON:API specification
**Authentication:** Bearer token (JWT)
**Rate Limit:** 60 requests/minute per API key

---

## Authentication

All requests require an `Authorization` header:

```bash
Authorization: Bearer YOUR_API_KEY
Accept: application/vnd.api+json
```

**Get your API key:**
1. Go to https://app.lemonsqueezy.com/settings/api
2. Click "Create API Key"
3. Select required permissions
4. Copy the key (shown only once!)

**Required permissions for skills:**
- ✅ Read: stores, products, orders, customers, subscriptions, discounts
- ✅ Write: discounts, refunds

---

## Endpoints Used by Skills

### 1. Get Store Info

**Endpoint:** `GET /v1/stores/{store_id}`

**Used by:** All skills (for validation)

**Example request:**
```bash
curl "https://api.lemonsqueezy.com/v1/stores/12345" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Accept: application/vnd.api+json"
```

**Example response:**
```json
{
  "data": {
    "type": "stores",
    "id": "12345",
    "attributes": {
      "name": "My Store",
      "slug": "my-store",
      "domain": "my-store.lemonsqueezy.com",
      "currency": "USD",
      "total_sales": 15000,
      "total_revenue": 450000
    }
  }
}
```

---

### 2. List Orders

**Endpoint:** `GET /v1/orders`

**Used by:** `/sales-dashboard`, `/customer-lookup`, `/refund-order`, `/resend-receipt`

**Query parameters:**
- `filter[store_id]` - Filter by store ID (required)
- `filter[user_email]` - Filter by customer email
- `page[size]` - Results per page (max 100)
- `page[number]` - Page number (1-indexed)

**Example request:**
```bash
curl "https://api.lemonsqueezy.com/v1/orders?filter[store_id]=12345&page[size]=10" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Accept: application/vnd.api+json"
```

**Example response:**
```json
{
  "data": [
    {
      "type": "orders",
      "id": "123456",
      "attributes": {
        "store_id": 12345,
        "customer_id": 789012,
        "identifier": "a1b2c3d4",
        "order_number": 12345,
        "user_name": "John Doe",
        "user_email": "john@example.com",
        "currency": "USD",
        "status": "paid",
        "subtotal": 1000,
        "discount_total": 100,
        "tax": 50,
        "total": 950,
        "refunded": 0,
        "created_at": "2026-01-01T10:00:00.000000Z",
        "first_order_item": {
          "product_name": "My Product",
          "variant_name": "Standard"
        }
      }
    }
  ],
  "meta": {
    "page": {
      "currentPage": 1,
      "from": 1,
      "lastPage": 5,
      "perPage": 10,
      "to": 10,
      "total": 50
    }
  }
}
```

**Order statuses:**
- `pending` - Payment processing
- `paid` - Payment successful
- `failed` - Payment failed
- `refunded` - Fully refunded
- `partial_refund` - Partially refunded

---

### 3. Get Customer

**Endpoint:** `GET /v1/customers/{customer_id}`

**Used by:** `/customer-lookup`

**Example request:**
```bash
curl "https://api.lemonsqueezy.com/v1/customers/789012" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Accept: application/vnd.api+json"
```

**Example response:**
```json
{
  "data": {
    "type": "customers",
    "id": "789012",
    "attributes": {
      "store_id": 12345,
      "name": "John Doe",
      "email": "john@example.com",
      "status": "active",
      "city": "New York",
      "region": "NY",
      "country": "US",
      "total_revenue_currency": "USD",
      "mrr": 0,
      "status_formatted": "Active",
      "country_formatted": "United States",
      "total_revenue_currency_formatted": "$0.00",
      "created_at": "2026-01-01T10:00:00.000000Z"
    }
  }
}
```

---

### 4. List Discounts

**Endpoint:** `GET /v1/discounts`

**Used by:** `/discount-analytics`

**Query parameters:**
- `filter[store_id]` - Filter by store ID (required)

**Example request:**
```bash
curl "https://api.lemonsqueezy.com/v1/discounts?filter[store_id]=12345" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Accept: application/vnd.api+json"
```

**Example response:**
```json
{
  "data": [
    {
      "type": "discounts",
      "id": "456789",
      "attributes": {
        "store_id": 12345,
        "name": "LAUNCH50",
        "code": "LAUNCH50",
        "amount": 50,
        "amount_type": "percent",
        "status": "published",
        "status_formatted": "Published",
        "duration": "once",
        "duration_in_months": null,
        "is_limited_redemptions": true,
        "max_redemptions": 100,
        "redemptions_count": 45,
        "starts_at": null,
        "expires_at": "2026-01-31T23:59:59.000000Z",
        "created_at": "2026-01-01T10:00:00.000000Z"
      }
    }
  ]
}
```

**Discount statuses:**
- `draft` - Not yet published
- `published` - Active and usable
- `expired` - Past expiry date

**Amount types:**
- `percent` - Percentage discount (e.g., 50 = 50%)
- `fixed` - Fixed amount discount (in cents, e.g., 1000 = $10.00)

---

### 5. Create Discount

**Endpoint:** `POST /v1/discounts`

**Used by:** `/create-discount-code`

**Example request:**
```bash
curl -X POST "https://api.lemonsqueezy.com/v1/discounts" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Accept: application/vnd.api+json" \
  -H "Content-Type: application/vnd.api+json" \
  -d '{
    "data": {
      "type": "discounts",
      "attributes": {
        "name": "LAUNCH50 - Product Launch",
        "code": "LAUNCH50",
        "amount": 50,
        "amount_type": "percent",
        "duration": "once",
        "max_redemptions": 100,
        "expires_at": "2026-01-31T23:59:59Z"
      },
      "relationships": {
        "store": {
          "data": {
            "type": "stores",
            "id": "12345"
          }
        }
      }
    }
  }'
```

**Required attributes:**
- `name` - Internal name (user-facing)
- `code` - Discount code (uppercase recommended)
- `amount` - Discount value
- `amount_type` - "percent" or "fixed"
- `duration` - "once", "repeating", or "forever"

**Optional attributes:**
- `max_redemptions` - Usage limit
- `expires_at` - Expiry timestamp (ISO 8601)
- `starts_at` - Start timestamp (ISO 8601)
- `duration_in_months` - For "repeating" duration

---

### 6. Create Refund

**Endpoint:** `POST /v1/refunds`

**Used by:** `/refund-order`

**Example request:**
```bash
curl -X POST "https://api.lemonsqueezy.com/v1/refunds" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Accept: application/vnd.api+json" \
  -H "Content-Type: application/vnd.api+json" \
  -d '{
    "data": {
      "type": "refunds",
      "attributes": {
        "amount": 950
      },
      "relationships": {
        "order": {
          "data": {
            "type": "orders",
            "id": "123456"
          }
        }
      }
    }
  }'
```

**Attributes:**
- `amount` - Refund amount in cents (omit for full refund)

**Response:**
```json
{
  "data": {
    "type": "refunds",
    "id": "111222",
    "attributes": {
      "order_id": 123456,
      "amount": 950,
      "amount_formatted": "$9.50",
      "refunded_at": "2026-01-06T10:00:00.000000Z",
      "created_at": "2026-01-06T10:00:00.000000Z"
    }
  }
}
```

**Notes:**
- Refunds are processed asynchronously
- Customer receives email notification automatically
- Refund appears in customer's original payment method (5-10 business days)
- Cannot refund more than order total
- Cannot refund already-refunded orders

---

### 7. Resend Order Receipt

**Endpoint:** `POST /v1/orders/{order_id}/resend-receipt`

**Used by:** `/resend-receipt`

**Example request:**
```bash
curl -X POST "https://api.lemonsqueezy.com/v1/orders/123456/resend-receipt" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Accept: application/vnd.api+json"
```

**Response:**
```json
{
  "data": {
    "type": "orders",
    "id": "123456",
    "attributes": {
      "receipt_sent_at": "2026-01-06T10:00:00.000000Z"
    }
  }
}
```

**Notes:**
- Email sent to original order email address
- Includes download links and PDF receipt
- Can be resent multiple times
- Check spam folder if customer doesn't receive

---

## Error Responses

**Common errors:**

### 401 Unauthorized
```json
{
  "errors": [
    {
      "status": "401",
      "title": "Unauthorized",
      "detail": "Invalid API key"
    }
  ]
}
```
**Fix:** Check API key is correct and not expired

### 403 Forbidden
```json
{
  "errors": [
    {
      "status": "403",
      "title": "Forbidden",
      "detail": "Insufficient permissions"
    }
  ]
}
```
**Fix:** Regenerate API key with required scopes

### 404 Not Found
```json
{
  "errors": [
    {
      "status": "404",
      "title": "Not Found",
      "detail": "Resource not found"
    }
  ]
}
```
**Fix:** Verify order/customer ID is correct

### 422 Unprocessable Entity
```json
{
  "errors": [
    {
      "status": "422",
      "title": "Unprocessable Entity",
      "detail": "The code field is required",
      "source": {
        "pointer": "/data/attributes/code"
      }
    }
  ]
}
```
**Fix:** Check all required fields are present

### 429 Too Many Requests
```json
{
  "errors": [
    {
      "status": "429",
      "title": "Too Many Requests",
      "detail": "Rate limit exceeded"
    }
  ]
}
```
**Fix:** Wait 60 seconds before retrying

---

## Rate Limiting

**Limit:** 60 requests per minute per API key

**Best practices:**
- Batch operations when possible
- Cache results for repeated queries
- Use pagination efficiently
- Implement exponential backoff for retries

**Rate limit headers:**
```
X-RateLimit-Limit: 60
X-RateLimit-Remaining: 45
X-RateLimit-Reset: 1704556800
```

---

## Pagination

All list endpoints support pagination:

**Query parameters:**
- `page[size]` - Results per page (default: 10, max: 100)
- `page[number]` - Page number (1-indexed)

**Response meta:**
```json
{
  "meta": {
    "page": {
      "currentPage": 1,
      "from": 1,
      "lastPage": 5,
      "perPage": 10,
      "to": 10,
      "total": 50
    }
  }
}
```

**Iterating through all pages:**
```python
page = 1
while True:
    url = f'https://api.lemonsqueezy.com/v1/orders?filter[store_id]={store_id}&page[size]=100&page[number]={page}'
    response = fetch(url)
    data = response['data']

    if not data:
        break

    # Process data
    for order in data:
        process(order)

    page += 1
```

---

## Currency Handling

**All amounts in cents:**
- `total: 1000` = $10.00
- `discount_total: 250` = $2.50

**Currency codes:** ISO 4217 (USD, EUR, GBP, AUD, etc.)

**Formatted amounts:**
- API provides `_formatted` fields
- Example: `"total_formatted": "$10.00"`

---

## Testing

**TEST mode:**
- Use TEST API key for development
- Transactions are simulated (no real charges)
- Data is isolated from production
- Test credit cards: Lemon Squeezy provides test card numbers

**PROD mode:**
- Use PROD API key for live operations
- Real transactions and charges
- Customer notifications sent
- Cannot be undone

**Always test in TEST mode first!**

---

## Additional Resources

- **Official API Docs:** https://docs.lemonsqueezy.com/api
- **API Changelog:** https://docs.lemonsqueezy.com/help/api/changelog
- **Status Page:** https://status.lemonsqueezy.com
- **Community:** https://discord.gg/lemonsqueezy

---

**Last updated:** January 2026
