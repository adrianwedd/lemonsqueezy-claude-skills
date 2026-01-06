# Troubleshooting Guide

Common issues and solutions for Lemon Squeezy Claude Skills.

---

## Authentication & API Key Issues

### ❌ Error: "401 Unauthorized"

**Symptoms:**
- Skills fail with "Invalid API key" or "Unauthorized" error
- All API requests return 401 status

**Causes:**
1. API key is incorrect or has typos
2. API key has expired
3. API key was deleted in Lemon Squeezy dashboard
4. Extra spaces/newlines in `.dev.vars` file

**Solutions:**

1. **Verify API key is correct:**
   ```bash
   # Check .dev.vars for extra spaces/newlines
   cat .dev.vars | grep LEMON_SQUEEZY_API_KEY

   # Test API key directly
   curl "https://api.lemonsqueezy.com/v1/users/me" \
     -H "Authorization: Bearer YOUR_API_KEY" \
     -H "Accept: application/vnd.api+json"
   ```

2. **Regenerate API key:**
   - Go to https://app.lemonsqueezy.com/settings/api
   - Delete old API key
   - Create new key with ALL required permissions
   - Update `.dev.vars` with new key
   - For production: `npx wrangler pages secret put LEMON_SQUEEZY_API_KEY`

3. **Check for environment variable loading:**
   ```bash
   # Are environment variables loaded?
   echo $LEMON_SQUEEZY_API_KEY

   # If empty, load .dev.vars:
   source .dev.vars
   ```

---

### ❌ Error: "403 Forbidden" or "Insufficient permissions"

**Symptoms:**
- Some skills work, others fail
- Error mentions "missing permissions" or "forbidden"
- Specific endpoints return 403

**Causes:**
API key doesn't have all required permissions

**Solution:**

1. **Delete and recreate API key with ALL scopes:**
   - Go to https://app.lemonsqueezy.com/settings/api
   - Delete existing API key
   - Click "Create API Key"
   - **Check ALL permission boxes:**
     - ✅ Read: stores
     - ✅ Read: products
     - ✅ Read: orders
     - ✅ Read: customers
     - ✅ Read: subscriptions
     - ✅ Read: discounts
     - ✅ Write: discounts
     - ✅ Write: refunds
   - Copy new key
   - Update `.dev.vars` and production secrets

2. **Verify permissions are working:**
   ```bash
   # Test read permissions
   curl "https://api.lemonsqueezy.com/v1/orders?filter[store_id]=YOUR_STORE_ID&page[size]=1" \
     -H "Authorization: Bearer YOUR_API_KEY" \
     -H "Accept: application/vnd.api+json"

   # Test write permissions (creates draft discount)
   curl -X POST "https://api.lemonsqueezy.com/v1/discounts" \
     -H "Authorization: Bearer YOUR_API_KEY" \
     -H "Content-Type: application/vnd.api+json" \
     -d '{"data":{"type":"discounts","attributes":{"name":"TEST","code":"TEST","amount":10,"amount_type":"percent"},"relationships":{"store":{"data":{"type":"stores","id":"YOUR_STORE_ID"}}}}}'
   ```

---

### ❌ Error: "Store ID not found"

**Symptoms:**
- Skills fail with "Invalid store ID"
- API returns "Store not found" or 404 error

**Causes:**
1. Wrong store ID in `.dev.vars`
2. Store ID is for different Lemon Squeezy account
3. Typo in `LEMON_SQUEEZY_STORE_ID`

**Solution:**

1. **Find your correct Store ID:**
   - Method 1: Check dashboard URL
     ```
     https://app.lemonsqueezy.com/store/12345/...
                                         ^^^^^ This is your Store ID
     ```

   - Method 2: Use API
     ```bash
     curl "https://api.lemonsqueezy.com/v1/stores" \
       -H "Authorization: Bearer YOUR_API_KEY" \
       -H "Accept: application/vnd.api+json"
     ```

2. **Update `.dev.vars`:**
   ```bash
   LEMON_SQUEEZY_STORE_ID=12345  # Use your actual Store ID
   ```

3. **Update production secrets:**
   ```bash
   npx wrangler pages secret put LEMON_SQUEEZY_STORE_ID
   # Enter your Store ID when prompted
   ```

---

## Skill Activation Issues

### ❌ Skills Don't Activate

**Symptoms:**
- Claude doesn't use skills even when keywords are mentioned
- Skills appear to be ignored
- No skill execution occurs

**Causes:**
1. Skills not in correct directory
2. Skill file format is incorrect
3. YAML frontmatter syntax error
4. Claude Code not detecting skills

**Solutions:**

1. **Verify skill directory structure:**
   ```bash
   # Skills must be in .claude/skills/
   ls -la .claude/skills/

   # Expected output:
   # customer-lookup/
   # sales-dashboard/
   # create-discount-code/
   # refund-order/
   # resend-receipt/
   # discount-analytics/
   ```

2. **Check skill file naming:**
   ```bash
   # Each skill must have skill.md file
   ls .claude/skills/*/skill.md

   # Expected output:
   # .claude/skills/customer-lookup/skill.md
   # .claude/skills/sales-dashboard/skill.md
   # ...
   ```

3. **Validate YAML frontmatter:**
   ```bash
   # Check for syntax errors
   head -n 10 .claude/skills/customer-lookup/skill.md

   # Expected format:
   # ---
   # name: customer-lookup
   # description: Find customer purchase history
   # triggers:
   #   - "find customer"
   #   - "lookup customer"
   # invoker: user|assistant
   # ---
   ```

4. **Restart Claude Code:**
   ```bash
   # CLI: exit and restart
   # IDE: reload window or restart IDE
   ```

5. **Use explicit trigger keywords:**
   ```
   Instead of: "Can you check this customer?"
   Try: "Find customer customer@example.com"
   ```

---

### ❌ Skills Execute But Fail

**Symptoms:**
- Skills activate correctly
- Execution starts but fails partway through
- Error messages appear

**Causes:**
1. Environment variables not loaded
2. API key/store ID incorrect
3. Network connectivity issues
4. Lemon Squeezy API downtime

**Solutions:**

1. **Check environment variables are loaded:**
   ```bash
   # In Claude Code session
   echo $LEMON_SQUEEZY_API_KEY
   echo $LEMON_SQUEEZY_STORE_ID

   # If empty, load .dev.vars:
   source .dev.vars
   ```

2. **Test API connectivity:**
   ```bash
   # Simple API test
   curl "https://api.lemonsqueezy.com/v1/stores/YOUR_STORE_ID" \
     -H "Authorization: Bearer $LEMON_SQUEEZY_API_KEY" \
     -H "Accept: application/vnd.api+json"
   ```

3. **Check Lemon Squeezy status:**
   - Visit: https://status.lemonsqueezy.com
   - Verify all systems operational

---

## Customer & Order Lookup Issues

### ❌ "Customer not found" (But Customer Exists)

**Symptoms:**
- `/customer-lookup` returns "not found"
- Customer definitely exists in Lemon Squeezy dashboard
- Email address is correct

**Causes:**
1. Email address has typo or wrong casing
2. Customer in different store
3. Customer has no orders (guest checkout)
4. API pagination issue

**Solutions:**

1. **Verify exact email address:**
   ```
   # Check Lemon Squeezy dashboard for exact email
   # Copy-paste email instead of typing
   # Check for extra spaces
   ```

2. **Check customer's store:**
   - Verify customer is in the store matching `LEMON_SQUEEZY_STORE_ID`
   - Check dashboard: Customers > filter by email

3. **Try lookup by order number instead:**
   ```
   Instead of: "Find customer customer@example.com"
   Try: "Lookup order #12345"
   ```

4. **Manual API check:**
   ```bash
   # List recent orders
   curl "https://api.lemonsqueezy.com/v1/orders?filter[store_id]=YOUR_STORE_ID&page[size]=100" \
     -H "Authorization: Bearer $LEMON_SQUEEZY_API_KEY" \
     -H "Accept: application/vnd.api+json" \
     | grep -i "customer@example.com"
   ```

---

### ❌ "Order not found"

**Symptoms:**
- `/refund-order` or `/resend-receipt` can't find order
- Order number is correct
- Order exists in dashboard

**Causes:**
1. Order number has typo
2. Order is in different store
3. Using order ID instead of order number
4. Order is pending (not yet paid)

**Solutions:**

1. **Verify order number format:**
   ```
   Correct: #12345 or 12345
   Incorrect: #a1b2c3d4 (that's the order identifier, not number)
   ```

2. **Check order status in dashboard:**
   - Orders > search for order number
   - Status must be "paid" (not "pending" or "failed")

3. **Use order identifier if number fails:**
   ```bash
   # Get order by identifier
   curl "https://api.lemonsqueezy.com/v1/orders?filter[store_id]=YOUR_STORE_ID" \
     -H "Authorization: Bearer $LEMON_SQUEEZY_API_KEY" \
     -H "Accept: application/vnd.api+json" \
     | grep -B5 -A5 "a1b2c3d4"
   ```

---

## Discount Code Issues

### ❌ "Discount code already exists"

**Symptoms:**
- `/create-discount-code` fails
- Error: "Code already exists" or "Code must be unique"

**Causes:**
Discount code with same name already exists (even if deleted)

**Solutions:**

1. **Check existing codes:**
   ```bash
   curl "https://api.lemonsqueezy.com/v1/discounts?filter[store_id]=YOUR_STORE_ID" \
     -H "Authorization: Bearer $LEMON_SQUEEZY_API_KEY" \
     -H "Accept: application/vnd.api+json" \
     | grep -i "YOUR_CODE"
   ```

2. **Use different code name:**
   ```
   Instead of: LAUNCH50
   Try: LAUNCH50-JAN or LAUNCH50-V2
   ```

3. **Delete old code first:**
   - Go to Lemon Squeezy dashboard
   - Discounts > find code
   - Delete permanently (not just unpublish)

---

### ❌ Discount code not applying at checkout

**Symptoms:**
- Code created successfully
- Customer can't use code at checkout
- Error: "Invalid discount code"

**Causes:**
1. Code is draft (not published)
2. Code has expired
3. Max redemptions reached
4. Code is product-specific (not store-wide)

**Solutions:**

1. **Check code status:**
   - Dashboard: Discounts > find code
   - Status must be "Published" (not "Draft")

2. **Verify expiry date:**
   ```
   # Code must not be expired
   expires_at: "2026-01-31T23:59:59Z"  # Future date
   ```

3. **Check redemption limit:**
   ```
   # If max_redemptions = redemptions_count, code is used up
   max_redemptions: 100
   redemptions_count: 100  # Can't use anymore
   ```

4. **Publish draft codes:**
   - Dashboard: Discounts > Edit > Status: Published

---

## Refund Issues

### ❌ "Cannot refund this order"

**Symptoms:**
- `/refund-order` fails
- Error: "Order cannot be refunded"

**Causes:**
1. Order already fully refunded
2. Order is still pending
3. Order payment failed
4. Refund amount exceeds order total

**Solutions:**

1. **Check order status:**
   ```bash
   curl "https://api.lemonsqueezy.com/v1/orders?filter[store_id]=YOUR_STORE_ID&filter[order_number]=12345" \
     -H "Authorization: Bearer $LEMON_SQUEEZY_API_KEY" \
     -H "Accept: application/vnd.api+json"

   # Check attributes.status and attributes.refunded
   ```

2. **Verify order is paid:**
   - Order status must be "paid" (not "pending" or "failed")

3. **Check existing refunds:**
   - Dashboard: Orders > [Order] > Refunds tab
   - If `refunded` amount = `total` amount, already fully refunded

4. **For partial refunds, check math:**
   ```
   Order total: $50.00 (5000 cents)
   Already refunded: $20.00 (2000 cents)
   Max additional refund: $30.00 (3000 cents)
   ```

---

## Email & Receipt Issues

### ❌ Customer didn't receive resent receipt

**Symptoms:**
- `/resend-receipt` executed successfully
- Customer says they didn't receive email

**Causes:**
1. Email in spam folder
2. Email address typo
3. Customer's email provider blocking
4. Lemon Squeezy email delay

**Solutions:**

1. **Check spam folder:**
   - Ask customer to check spam/junk
   - Search for "lemonsqueezy.com" sender

2. **Verify email address:**
   ```bash
   # Check order's email address
   curl "https://api.lemonsqueezy.com/v1/orders/ORDER_ID" \
     -H "Authorization: Bearer $LEMON_SQUEEZY_API_KEY" \
     -H "Accept: application/vnd.api+json" \
     | grep user_email
   ```

3. **Wait 5-10 minutes:**
   - Lemon Squeezy emails can be delayed
   - Check dashboard: Orders > [Order] > Activity log

4. **Alternative: Provide direct download link:**
   - Dashboard: Orders > [Order] > Copy download link
   - Share link directly with customer (temporary workaround)

---

## Performance & Rate Limiting

### ❌ "429 Too Many Requests"

**Symptoms:**
- Skills fail with "Rate limit exceeded"
- Error code 429
- Happens after multiple rapid requests

**Causes:**
Exceeded 60 requests/minute API limit

**Solutions:**

1. **Wait 60 seconds before retrying:**
   ```
   Rate limit resets every minute
   ```

2. **Reduce API calls:**
   - Use `/sales-dashboard` instead of multiple `/customer-lookup` calls
   - Fetch larger page sizes (up to 100) instead of many small requests

3. **Implement caching:**
   - Cache customer lookups for 5 minutes
   - Cache discount codes for 15 minutes
   - Cache sales data for 1 hour

4. **Check rate limit headers:**
   ```bash
   curl -i "https://api.lemonsqueezy.com/v1/orders?filter[store_id]=YOUR_STORE_ID&page[size]=1" \
     -H "Authorization: Bearer $LEMON_SQUEEZY_API_KEY" \
     -H "Accept: application/vnd.api+json" \
     | grep X-RateLimit

   # Shows:
   # X-RateLimit-Limit: 60
   # X-RateLimit-Remaining: 45
   # X-RateLimit-Reset: 1704556800
   ```

---

## Production Deployment Issues

### ❌ Skills work locally but not in production

**Symptoms:**
- Skills work perfectly in local development
- Fail in production (Cloudflare Pages, Vercel, etc.)

**Causes:**
1. Environment variables not set in production
2. Different API key used in production
3. Incorrect store ID in production

**Solutions:**

1. **Verify production environment variables:**

   **Cloudflare Pages:**
   ```bash
   # Check secrets are set
   npx wrangler pages secret list --project-name=your-project

   # If missing, add:
   npx wrangler pages secret put LEMON_SQUEEZY_API_KEY
   npx wrangler pages secret put LEMON_SQUEEZY_STORE_ID
   ```

   **Vercel:**
   ```bash
   # Check environment variables in dashboard
   # Or via CLI:
   vercel env ls

   # Add if missing:
   vercel env add LEMON_SQUEEZY_API_KEY
   vercel env add LEMON_SQUEEZY_STORE_ID
   ```

2. **Test production API key:**
   ```bash
   # Use PROD API key (not TEST)
   curl "https://api.lemonsqueezy.com/v1/users/me" \
     -H "Authorization: Bearer YOUR_PROD_API_KEY" \
     -H "Accept: application/vnd.api+json"
   ```

3. **Redeploy after setting secrets:**
   ```bash
   # Cloudflare Pages
   npx wrangler pages deploy

   # Vercel
   vercel --prod
   ```

---

## Getting Additional Help

If none of these solutions work:

1. **Check Lemon Squeezy Status:**
   - https://status.lemonsqueezy.com
   - Check for ongoing incidents

2. **Review API Documentation:**
   - https://docs.lemonsqueezy.com/api
   - Check for API changes or updates

3. **Enable Debug Logging:**
   ```bash
   # Add to skill for debugging
   echo "API Response: $response"
   echo "Status Code: $status_code"
   ```

4. **GitHub Issues:**
   - https://github.com/adrianwedd/lemonsqueezy-claude-skills/issues
   - Include: error message, skill name, API response (sanitized)

5. **Lemon Squeezy Support:**
   - Contact: support@lemonsqueezy.com
   - Include: API key scope, endpoint, error response

---

**Last updated:** January 2026
