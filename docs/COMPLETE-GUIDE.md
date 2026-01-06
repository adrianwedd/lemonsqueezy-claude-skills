---
title: Lemon Squeezy Skills - Complete Guide
description: Comprehensive documentation for all 6 Lemon Squeezy automation skills
version: 1.0
last_updated: 2026-01-06
---

# Lemon Squeezy Skills - Complete Guide

**Platform:** Lemon Squeezy (Merchant of Record payment platform)
**Store:** This Wasn't in the Brochure
**Store ID:** 264940
**Products:** Main Book ($5-$30 Pay What You Can), Quick Maps (Free Lead Magnet)
**Integration:** Cloudflare Pages + Astro SSR + KV Sessions

---

## Table of Contents

1. [Overview](#overview)
2. [Authentication & Setup](#authentication--setup)
3. [Skill Directory](#skill-directory)
4. [Quick Reference](#quick-reference)
5. [Common Workflows](#common-workflows)
6. [API Reference](#api-reference)
7. [Troubleshooting](#troubleshooting)
8. [Best Practices](#best-practices)

---

## Overview

### What Are These Skills?

Six specialized Claude Code skills for automating Lemon Squeezy payment platform operations:

1. **`/customer-lookup`** - Find customers by email/order, view purchase history
2. **`/sales-dashboard`** - Revenue metrics, order counts, top products
3. **`/create-discount-code`** - Generate promo codes with usage limits
4. **`/refund-order`** - Process full/partial refunds instantly
5. **`/resend-receipt`** - Resend download links to customers
6. **`/discount-analytics`** - Marketing attribution and ROI tracking

### Why Use Skills Instead of Dashboard?

**Speed:** Process refunds in 30 seconds vs. 3 minutes in dashboard
**Automation:** Generate launch codes in one command
**Context:** Full customer history without switching windows
**Attribution:** See which marketing channels work
**Support:** Instant customer support without login

**Time saved:** ~15-20 hours/week during launch, ~5 hours/week ongoing

---

## Authentication & Setup

### Environment Variables

All skills use these credentials from `.dev.vars` (local) or Cloudflare Pages secrets (production):

```bash
LEMON_SQUEEZY_API_KEY=eyJ0eXAiOiJKV1Qi...  # JWT token
LEMON_SQUEEZY_STORE_ID=264940
LEMON_SQUEEZY_WEBHOOK_SECRET=TwoShipsOneStormNoMap
LEMON_SQUEEZY_PRODUCT_ID=751530
LEMON_SQUEEZY_VARIANT_ID=1182762
LEMON_SQUEEZY_CHECKOUT_URL=https://thiswasntinthebrochure.lemonsqueezy.com/checkout/buy/...
```

### API Key Permissions Required

**Essential scopes:**
- ✅ Read stores
- ✅ Read products
- ✅ Read orders
- ✅ Read customers
- ✅ Read subscriptions
- ✅ Read discounts
- ✅ Write discounts
- ✅ Write refunds

### Local Development Setup

1. **Create `.dev.vars` file:**
```bash
cp website/.dev.vars.example website/.dev.vars
# Add credentials from Lemon Squeezy → Settings → API
```

2. **Test API key:**
```bash
source .dev.vars
curl "https://api.lemonsqueezy.com/v1/users/me" \
  -H "Authorization: Bearer $LEMON_SQUEEZY_API_KEY"
```

3. **Update Cloudflare Pages secrets:**
```bash
echo "$LEMON_SQUEEZY_API_KEY" | npx wrangler pages secret put LEMON_SQUEEZY_API_KEY
```

---

## Skill Directory

### 1. Customer Lookup (`/customer-lookup`)

**Purpose:** Find customer purchase history and support details

**Common Uses:**
- "Can you check if customer@example.com has purchased?"
- "Look up order #12345"
- "Find all orders for this customer"

**What It Returns:**
- Customer name, email, location, total spent
- All orders (status, products, dates)
- Active subscriptions (if any)
- License keys (if applicable)

**Example Output:**
```
👤 CUSTOMER DETAILS
Name: John Doe
Email: customer@example.com
Total Spent: $29.97 AUD
Customer Since: December 31, 2025

📦 ORDERS (6 total)
1. Order #2649406 - $4.99 AUD - Paid ✅
   Product: This Wasn't in the Brochure
   Date: 2025-12-31
```

**When to Use:**
- Before refunding (verify order exists)
- Customer support (see full history)
- Verify purchase before granting access

---

### 2. Sales Dashboard (`/sales-dashboard`)

**Purpose:** Revenue metrics and business analytics

**Common Uses:**
- "How are sales today?"
- "What's our revenue this week?"
- "Show me recent orders"

**What It Returns:**
- Today/week/month/all-time revenue
- Order counts by status (paid, refunded, pending)
- Recent orders (last 10)
- Top products/variants
- Geographic breakdown (top countries)
- Refund rate

**Example Output:**
```
📊 SALES DASHBOARD
Total Orders: 6
Paid Orders: 6
Refunded Orders: 0
Total Revenue: $29.97 AUD
Average Order: $5.00

🕐 RECENT ORDERS (Last 5)
1. Order #2649406 - $4.99 AUD - Adrian Wedd (Sydney, AU) - 2 hours ago ✅
...
```

**When to Use:**
- Morning business check
- Launch day tracking
- Weekly revenue review
- Financial reporting

---

### 3. Create Discount Code (`/create-discount-code`)

**Purpose:** Generate promotional codes for marketing campaigns

**Common Uses:**
- "Create LAUNCH50 for 50% off, limit 100 uses"
- "Create BETA100 for 100% off, limit 20"
- "Create podcast code PODCAST30 for 30% off"

**What It Creates:**
- Percentage discounts (1-100%)
- Fixed amount discounts ($5 off)
- Usage limits (total + per-customer)
- Expiry dates
- Product restrictions

**Example Output:**
```
# ✅ Discount Code Created

Code: LAUNCH50
Type: 50% off
Status: Published ✅

Max uses: 100
Expires: 2026-01-12 at 11:59 PM
```

**Templates Available:**
1. Launch Promotion (50% off, 100 uses, 7 days)
2. Beta Reader Reward (100% off, 20 uses)
3. Podcast Appearance (30% off, unlimited)
4. Seasonal Sale (25% off, 30 days)
5. Affiliate/Partner (20% off, unlimited)

---

### 4. Refund Order (`/refund-order`)

**Purpose:** Process customer refunds quickly

**Common Uses:**
- "Refund order #12345"
- "Issue refund to customer@example.com"
- "Give $5 refund to order #12345"

**What It Does:**
- Finds order by number or email
- Verifies refund eligibility
- Processes full or partial refund
- Sends automatic customer notification
- Updates order status

**Example Output:**
```
# ✅ Refund Processed Successfully

Order Number: #12345
Customer: John Doe (customer@example.com)
Refund Amount: $15.00 AUD (100% refund)
Status: Processed ✅

What Happens Next:
1. ✅ Customer automatically notified via email
2. ✅ Refund processed through Stripe
3. ⏳ Customer receives refund in 5-10 business days
```

**Refund Policy Tips:**
- No questions asked: First 30 days
- Goodwill refunds: Technical issues, dissatisfaction
- Partial refunds: Minor issues, customer satisfaction
- No refund: Abuse (downloaded all content, wants refund)

---

### 5. Resend Receipt (`/resend-receipt`)

**Purpose:** Resend download links (solves #1 support request)

**Common Uses:**
- "Customer lost download link for order #12345"
- "Resend receipt to customer@example.com"
- "Email went to spam, can you resend?"

**What It Does:**
- Finds order by number or email
- Verifies order is paid (not refunded)
- Triggers receipt re-send from Lemon Squeezy
- Customer receives fresh download links

**Example Output:**
```
# ✅ Receipt Resent Successfully

Order Number: #12345
Customer: John Doe
Email: customer@example.com
Sent at: January 6, 2026 10:00 AM

What the Customer Received:
✅ Order confirmation email
✅ Download links for all purchased files
✅ PDF receipt
```

**Common Scenarios:**
- Email went to spam → Resend + spam folder instructions
- Never got confirmation → Verify order, resend, troubleshoot
- Need to forward to spouse → Resend (they can forward)
- Changed email address → Cannot change, provide workaround

---

### 6. Discount Analytics (`/discount-analytics`)

**Purpose:** Marketing attribution and promo code performance

**Common Uses:**
- "Show discount code performance"
- "Which codes worked best?"
- "Compare PODCAST30 vs EMAIL30"

**What It Returns:**
- All discount codes with redemption counts
- Revenue per code (gross vs discounted)
- Top performing codes (by volume, revenue, margin)
- Marketing attribution (which channels work)
- ROI analysis
- Underperforming codes

**Example Output:**
```
# 📊 Discount Code Analytics

## Summary
Total Codes: 5
Total Redemptions: 112
Revenue (with discounts): $892.00 AUD
Total Discount Given: $445.00 AUD

## Top Performing Codes
1. LAUNCH50 - 45 redemptions, $337.50 revenue
2. PODCAST30 - 23 redemptions, $241.50 revenue
3. EMAIL25 - 18 redemptions, $202.50 revenue

## Marketing Attribution
Launch Event (LAUNCH50): 40% of all sales
Podcast (PODCAST30): Best revenue per redemption ($10.50)
Email List (EMAIL25): Most sustainable (lower discount)
```

**Insights Provided:**
- Which marketing channels drive sales
- Optimal discount percentage
- Launch code vs ongoing code performance
- Codes to extend/expire/promote

---

## Quick Reference

### Skill Invocation Commands

```bash
# Customer Support
/customer-lookup customer@example.com
/customer-lookup order #12345
/resend-receipt order #12345
/refund-order #12345 (full refund)
/refund-order #12345 $5 (partial refund)

# Business Analytics
/sales-dashboard
/discount-analytics
/discount-analytics LAUNCH50 (specific code)

# Marketing
/create-discount-code LAUNCH50 50% 100 uses 7 days
/create-discount-code BETA100 100% 20 uses
```

### Common Support Workflows

**Workflow 1: "I lost my download link"**
```
1. /customer-lookup customer@example.com
2. Verify order status (paid, not refunded)
3. /resend-receipt #12345
4. Confirm customer received email
```

**Workflow 2: "I want a refund"**
```
1. /customer-lookup customer@example.com
2. Review order history and reason
3. /refund-order #12345
4. Send empathetic follow-up email
```

**Workflow 3: "I bought the wrong edition"**
```
1. /customer-lookup customer@example.com
2. Grant access to correct edition (no refund)
3. /resend-receipt with new edition link
4. Customer keeps both editions (goodwill)
```

### Launch Day Workflow

**Pre-Launch:**
```
1. /create-discount-code LAUNCH50 50% 100 uses 7 days
2. /create-discount-code EARLYBIRD40 40% 50 uses 3 days
3. Test codes in checkout
```

**During Launch:**
```
1. /sales-dashboard (morning check)
2. /discount-analytics (track code performance)
3. /customer-lookup (support requests)
4. /resend-receipt (lost links)
```

**Post-Launch Review:**
```
1. /discount-analytics (which codes worked?)
2. /sales-dashboard (total revenue)
3. Decide: extend LAUNCH50 or create LAUNCH25 successor
```

---

## API Reference

### Base URL
```
https://api.lemonsqueezy.com/v1
```

### Headers (All Requests)
```
Accept: application/vnd.api+json
Content-Type: application/vnd.api+json
Authorization: Bearer $LEMON_SQUEEZY_API_KEY
```

### Key Endpoints

**Customers:**
```
GET /customers?filter[email]={email}&filter[store_id]={store_id}
GET /customers/{customer_id}
```

**Orders:**
```
GET /orders?filter[store_id]={store_id}
GET /orders?filter[customer_id]={customer_id}
GET /orders/{order_id}
POST /orders/{order_id}/refund
POST /orders/{order_id}/resend-receipt
```

**Discounts:**
```
GET /discounts?filter[store_id]={store_id}
POST /discounts
GET /discounts/{discount_id}
DELETE /discounts/{discount_id}
```

### Response Format (JSON:API)

```json
{
  "data": {
    "type": "orders",
    "id": "123456",
    "attributes": {
      "order_number": 12345,
      "user_email": "customer@example.com",
      "total": 1500,
      "currency": "AUD",
      "status": "paid"
    },
    "relationships": {
      "customer": {
        "data": {
          "type": "customers",
          "id": "789"
        }
      }
    }
  }
}
```

### Pagination

```bash
# First page
GET /orders?filter[store_id]=264940&page[size]=10&page[number]=1

# Response includes
{
  "meta": {
    "page": {
      "currentPage": 1,
      "total": 100,
      "lastPage": 10
    }
  },
  "links": {
    "first": "...",
    "last": "...",
    "next": "..."
  }
}
```

### Rate Limits

- **60 requests per minute** per API key
- Applies across all endpoints
- 429 status code if exceeded
- Wait 60 seconds before retry

---

## Troubleshooting

### API Key Issues

**Problem:** 401 Unauthorized
```
Error: Unauthorized

Solution:
1. Verify API key in .dev.vars
2. Check Cloudflare Pages secrets
3. Regenerate API key in Lemon Squeezy
4. Update both local and production
```

**Problem:** 403 Forbidden (Missing Scopes)
```
Error: The {resource} endpoint requires {scope} permission

Solution:
1. Go to https://app.lemonsqueezy.com/settings/api
2. Delete old API key
3. Create new with all scopes checked
4. Update .dev.vars and Cloudflare secrets
```

### Common Errors

**Order Not Found:**
```
Causes:
- Order number typo
- Email typo
- Order still pending
- Order in different store

Solutions:
- Ask customer for confirmation email
- Verify order number carefully
- Check order status in dashboard
```

**Already Refunded:**
```
Causes:
- Order refunded previously
- Duplicate refund attempt

Solutions:
- Check refund history
- Inform customer of refund date
- Verify bank statement if disputed
```

**Cannot Resend Receipt:**
```
Causes:
- Order pending (payment incomplete)
- Order refunded
- Email bounced/invalid

Solutions:
- Wait for payment completion
- Verify email address
- Use manual delivery workaround
```

### Performance Issues

**Slow API Responses:**
```
Solutions:
1. Reduce page size (100 → 10)
2. Use pagination
3. Cache results (5-10 minutes)
4. Filter by date range
```

**Rate Limit Exceeded:**
```
Solutions:
1. Wait 60 seconds
2. Batch requests
3. Implement exponential backoff
4. Cache frequently accessed data
```

---

## Best Practices

### Security

**API Key Protection:**
- ✅ Store in .dev.vars (gitignored)
- ✅ Use Cloudflare Pages secrets for production
- ✅ Never commit to git
- ✅ Rotate keys every 90 days
- ❌ Don't share keys via email/Slack
- ❌ Don't log keys in error messages

**Customer Data:**
- ✅ Verify customer identity before refunding
- ✅ Mask emails in logs (cus****@example.com)
- ❌ Don't reveal payment details
- ❌ Don't refund to different accounts

### Customer Support

**Response Time Targets:**
- Lost download link: <5 minutes (use /resend-receipt)
- Refund request: <1 hour (use /refund-order)
- General inquiry: <24 hours

**Support Templates:**
- Keep empathetic, professional tone
- Offer solutions before saying no
- Use goodwill refunds strategically
- Follow up after resolution

### Marketing

**Discount Code Strategy:**
- Launch codes: 40-50% discount
- Ongoing codes: 20-30% discount
- 100% codes: Sparingly (goodwill only)
- Time limits: Create urgency
- Usage limits: Prevent abuse

**Attribution Tracking:**
- Unique code per channel
- Track redemptions weekly
- Compare ROI across channels
- Double down on winners

### Performance

**Caching:**
```javascript
// Cache sales dashboard for 5 minutes
const CACHE_TTL = 300; // 5 minutes
const cached = cache.get('sales-dashboard');
if (cached && cached.timestamp > Date.now() - CACHE_TTL) {
  return cached.data;
}
```

**Pagination:**
```javascript
// For stores with >100 orders
const allOrders = [];
let page = 1;
while (page <= lastPage) {
  const response = await fetch(`/orders?page[number]=${page}`);
  allOrders.push(...response.data);
  page++;
}
```

---

## Skill Comparison Matrix

| Feature | customer-lookup | sales-dashboard | create-discount | refund-order | resend-receipt | discount-analytics |
|---------|----------------|-----------------|----------------|--------------|----------------|--------------------|
| **Read Only** | ✅ | ✅ | ❌ | ❌ | ❌ | ✅ |
| **Write Operations** | ❌ | ❌ | ✅ | ✅ | ✅ | ❌ |
| **Customer Support** | ✅ | ❌ | ❌ | ✅ | ✅ | ❌ |
| **Business Analytics** | ❌ | ✅ | ❌ | ❌ | ❌ | ✅ |
| **Marketing** | ❌ | ❌ | ✅ | ❌ | ❌ | ✅ |
| **Typical Use** | Daily | Daily | Weekly | As needed | Daily | Weekly |
| **Time Saved** | 2 min/lookup | 5 min/check | 3 min/code | 3 min/refund | 1 min/resend | 20 min/report |

---

## Future Enhancements

### Planned Skills

1. **`/order-lookup`** - Find order by number (fast support)
2. **`/license-key-tool`** - Manage premium content access
3. **`/webhook-test`** - Verify webhook integration
4. **`/customer-export`** - Build email list (CSV)
5. **`/subscription-manager`** - Handle recurring content

### Automation Ideas

- Auto-resend receipts after webhook failure
- Auto-extend popular discount codes
- Auto-alert when codes near expiry
- Auto-generate launch day report
- Self-service customer portal

---

## Support & Resources

**Lemon Squeezy Documentation:**
- API Docs: https://docs.lemonsqueezy.com/api
- Dashboard: https://app.lemonsqueezy.com
- Support: https://lemonsqueezy.com/support
- Status: https://status.lemonsqueezy.com

**Project Resources:**
- Skills Directory: `.claude/skills/`
- API Credentials: `.dev.vars` (local)
- Production Secrets: Cloudflare Pages settings
- Website: https://thiswasntinthebrochure.wtf

**Questions?**
Update this guide or create new skills as needed. All skills follow the same pattern:
1. Read skill documentation
2. Fetch data from API
3. Process/calculate metrics
4. Present results in markdown
5. Handle errors gracefully

---

**Last Updated:** January 6, 2026
**Version:** 1.0
**Status:** All 6 skills tested and production-ready
