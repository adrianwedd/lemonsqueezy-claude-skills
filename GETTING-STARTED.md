# Getting Started with Lemon Squeezy Claude Skills

This guide will walk you through installing and configuring the Lemon Squeezy skills for Claude Code.

---

## Prerequisites

Before you begin, make sure you have:

1. **Claude Code installed**
   - CLI: `npm install -g claude-code`
   - Or use IDE integration (VS Code, JetBrains)

2. **Lemon Squeezy account**
   - Sign up at https://lemonsqueezy.com
   - Create at least one product

3. **Lemon Squeezy API key**
   - Go to https://app.lemonsqueezy.com/settings/api
   - Click "Create API Key"
   - Check ALL permission scopes:
     - ✅ Read stores
     - ✅ Read products
     - ✅ Read orders
     - ✅ Read customers
     - ✅ Read subscriptions
     - ✅ Read discounts
     - ✅ Write discounts
     - ✅ Write refunds
   - Copy the API key (you'll only see it once!)

---

## Step 1: Install Skills

### Option A: Direct Copy (Quickest)

```bash
# Clone this repo
git clone https://github.com/adrianwedd/lemonsqueezy-claude-skills.git

# Navigate to your project
cd your-project

# Copy skills to Claude Code directory
cp -r ../lemonsqueezy-claude-skills/skills/ .claude/skills/lemonsqueezy/
```

### Option B: Git Submodule (Recommended for ongoing updates)

```bash
# Navigate to your project
cd your-project

# Add as submodule
git submodule add https://github.com/adrianwedd/lemonsqueezy-claude-skills.git .claude/skills/lemonsqueezy

# Initialize and update
git submodule update --init --recursive
```

### Option C: Download ZIP

1. Download latest release: https://github.com/adrianwedd/lemonsqueezy-claude-skills/releases
2. Extract ZIP file
3. Copy `skills/` folder to `your-project/.claude/skills/lemonsqueezy/`

---

## Step 2: Configure API Credentials

### For Local Development

Create a `.dev.vars` file in your project root:

```bash
# Copy example file
cp .claude/skills/lemonsqueezy/examples/.dev.vars.example .dev.vars
```

Edit `.dev.vars` with your credentials:

```bash
# Lemon Squeezy API Credentials (Local Development Only)
# Get these from: https://app.lemonsqueezy.com/settings/api
#
# ⚠️ NEVER commit this file to git (add to .gitignore)

# Your API Key
LEMON_SQUEEZY_API_KEY=your_api_key_here

# Your Store ID (find in Lemon Squeezy dashboard URL)
LEMON_SQUEEZY_STORE_ID=12345

# Webhook Secret (optional, for webhook verification)
LEMON_SQUEEZY_WEBHOOK_SECRET=your_webhook_secret

# Product IDs (optional, for specific product operations)
LEMON_SQUEEZY_PRODUCT_ID=123456
LEMON_SQUEEZY_VARIANT_ID=789012

# Checkout URL (optional, for direct links)
LEMON_SQUEEZY_CHECKOUT_URL=https://your-store.lemonsqueezy.com/checkout/buy/...
```

**Important:** Add `.dev.vars` to your `.gitignore`:

```bash
echo ".dev.vars" >> .gitignore
```

### For Production (Cloudflare Pages)

```bash
# Set production secrets
npx wrangler pages secret put LEMON_SQUEEZY_API_KEY
npx wrangler pages secret put LEMON_SQUEEZY_STORE_ID
npx wrangler pages secret put LEMON_SQUEEZY_WEBHOOK_SECRET
```

### For Production (Vercel)

```bash
# Set environment variables
vercel env add LEMON_SQUEEZY_API_KEY
vercel env add LEMON_SQUEEZY_STORE_ID
vercel env add LEMON_SQUEEZY_WEBHOOK_SECRET
```

### For Production (Other Platforms)

Add environment variables through your platform's dashboard.

---

## Step 3: Find Your Store ID

Your Store ID is in the Lemon Squeezy dashboard URL:

```
https://app.lemonsqueezy.com/store/YOUR_STORE_ID/...
                                    ^^^^^^^^^^^^^
                                    This is your Store ID
```

Or get it via API:

```bash
curl "https://api.lemonsqueezy.com/v1/stores" \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Accept: application/vnd.api+json"
```

---

## Step 4: Test Your Setup

### Test API Connection

```bash
# Load environment variables
source .dev.vars

# Test API key
curl "https://api.lemonsqueezy.com/v1/users/me" \
  -H "Authorization: Bearer $LEMON_SQUEEZY_API_KEY" \
  -H "Accept: application/vnd.api+json"
```

**Expected response:**
```json
{
  "data": {
    "type": "users",
    "id": "123456",
    "attributes": {
      "name": "Your Name",
      "email": "your@email.com"
    }
  }
}
```

### Test Skills in Claude Code

1. **Start Claude Code:**
   ```bash
   claude-code
   # Or open your IDE with Claude integration
   ```

2. **Test customer lookup:**
   ```
   Ask Claude: "Can you check if customer@example.com has purchased?"
   ```

3. **Test sales dashboard:**
   ```
   Ask Claude: "Show me sales dashboard"
   ```

4. **Test discount creation:**
   ```
   Ask Claude: "Create TEST10 discount code for 10% off"
   ```

---

## Step 5: Understanding Skill Triggers

Skills activate when Claude detects relevant keywords in your message:

| Skill | Trigger Keywords | Example |
|-------|------------------|---------|
| `/customer-lookup` | "find customer", "lookup", "check if purchased" | "Find customer@example.com" |
| `/sales-dashboard` | "sales", "revenue", "how many orders", "dashboard" | "How are sales today?" |
| `/create-discount-code` | "create discount", "promo code", "coupon" | "Create LAUNCH50" |
| `/refund-order` | "refund", "issue refund", "process refund" | "Refund order #12345" |
| `/resend-receipt` | "resend receipt", "send download link", "lost email" | "Customer lost their link" |
| `/discount-analytics` | "discount analytics", "promo performance", "which codes work" | "Show discount performance" |

**Pro tip:** You don't need to use exact slash commands. Just ask naturally!

---

## Step 6: Common First Tasks

### Create Your First Discount Code

```
You: "Create a launch discount code LAUNCH50 for 50% off, limit 100 uses, expires in 7 days"

Claude: [Uses /create-discount-code]
  ✅ Discount Code Created
  Code: LAUNCH50
  Type: 50% off
  Max uses: 100
  Expires: [7 days from now]
  Status: Published ✅
```

### Check Your Sales

```
You: "How are sales today?"

Claude: [Uses /sales-dashboard]
  📊 SALES DASHBOARD
  Total Orders: 6
  Total Revenue: $29.97 AUD
  Average Order: $5.00

  🕐 Recent Orders:
  1. Order #2649406 - $4.99 - Adrian Wedd - 2 hours ago ✅
  ...
```

### Help a Customer

```
You: "Customer lost their download link for order #12345"

Claude: [Uses /resend-receipt]
  ✅ Receipt Resent Successfully
  Order Number: #12345
  Customer: John Doe
  Email: customer@example.com
  Sent at: [timestamp]
```

---

## Troubleshooting

### "API key invalid"

**Problem:** 401 Unauthorized error

**Solution:**
1. Verify API key in `.dev.vars` is correct (no extra spaces)
2. Check API key hasn't expired
3. Regenerate API key in Lemon Squeezy dashboard
4. Update `.dev.vars` with new key

### "Missing permissions"

**Problem:** 403 Forbidden error

**Solution:**
1. Go to https://app.lemonsqueezy.com/settings/api
2. Delete old API key
3. Create new key with ALL scopes checked
4. Update `.dev.vars` with new key

### "Order not found"

**Problem:** Skills can't find customer/order

**Solution:**
1. Verify order number (no typos, no spaces)
2. Check email address spelling
3. Confirm order is in the correct store
4. Check order status (might be pending)

### "Skills not activating"

**Problem:** Claude doesn't use skills

**Solution:**
1. Verify skills are in `.claude/skills/` directory
2. Check `skill.md` files have proper YAML frontmatter
3. Restart Claude Code
4. Use explicit trigger keywords

---

## Next Steps

1. **Read the [Complete Guide](docs/COMPLETE-GUIDE.md)** for advanced usage
2. **Review [Examples](docs/EXAMPLES.md)** for real-world scenarios
3. **Check [API Reference](docs/API-REFERENCE.md)** for technical details
4. **Join [Discussions](https://github.com/adrianwedd/lemonsqueezy-claude-skills/discussions)** to share tips

---

## Production Deployment Checklist

Before going live:

- [ ] API key has all required permissions
- [ ] Production API key created (not TEST mode)
- [ ] Environment variables set in production platform
- [ ] `.dev.vars` added to `.gitignore`
- [ ] Webhook configured (if using email delivery)
- [ ] Test all skills in production environment
- [ ] Set up monitoring/alerts for errors
- [ ] Document your specific setup for your team

---

## Getting Help

- **Documentation:** [Complete Guide](docs/COMPLETE-GUIDE.md)
- **Issues:** [GitHub Issues](https://github.com/adrianwedd/lemonsqueezy-claude-skills/issues)
- **Discussions:** [GitHub Discussions](https://github.com/adrianwedd/lemonsqueezy-claude-skills/discussions)
- **Lemon Squeezy Docs:** https://docs.lemonsqueezy.com

---

**Ready to automate? Start with `/sales-dashboard` to see your current metrics!** 🚀
