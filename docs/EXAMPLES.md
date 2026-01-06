# Real-World Usage Examples

This guide shows practical examples of using Lemon Squeezy skills in real scenarios.

---

## Product Launch Day

### Scenario: You're launching a new book and need to monitor sales, handle support, and track marketing channels.

**Morning (Pre-Launch):**

```
You: "Create LAUNCH50 discount code for 50% off, limit 100 uses, expires in 7 days"

Claude: [Uses /create-discount-code]
✅ Discount Code Created
Code: LAUNCH50
Type: 50% off
Max uses: 100 (0 used so far)
Expires: 2026-01-13 23:59:59 UTC
Status: Published ✅

Share this code with your launch list!
```

```
You: "Create PODCAST30 for 30% off, unlimited uses, expires in 30 days"

Claude: [Uses /create-discount-code]
✅ Discount Code Created
Code: PODCAST30
Type: 30% off
Max uses: Unlimited
Expires: 2026-02-05 23:59:59 UTC
Status: Published ✅

Ready for your podcast interview!
```

**Launch Hour (10 AM):**

```
You: "How are sales so far?"

Claude: [Uses /sales-dashboard]
📊 SALES DASHBOARD
Period: All-time
Store: This Wasn't in the Brochure

💰 REVENUE SUMMARY
Total Revenue: $149.50 USD
Total Orders: 30
Average Order Value: $4.98

📈 RECENT ACTIVITY
Today: 30 orders ($149.50)
This week: 30 orders ($149.50)
This month: 30 orders ($149.50)

🔥 TOP PRODUCTS
1. "This Wasn't in the Brochure" - Main Book - 25 sales ($124.75)
2. "This Wasn't in the Brochure" - Premium Bundle - 5 sales ($24.75)

🌍 TOP COUNTRIES
1. United States - 18 orders (60%)
2. Australia - 8 orders (27%)
3. United Kingdom - 4 orders (13%)
```

**Afternoon Check:**

```
You: "Which discount codes are working best?"

Claude: [Uses /discount-analytics]
📊 DISCOUNT CODE ANALYTICS

🏆 TOP PERFORMING CODES (by redemptions)

1. LAUNCH50
   📊 45 redemptions (45% of 100 max)
   💰 $0.00 revenue (100% discount)
   📈 Trending: High usage in first 6 hours
   ⚠️ Warning: 55 uses remaining

2. PODCAST30
   📊 12 redemptions
   💰 $42.00 revenue
   📈 Average order: $3.50
   💡 Best ROI among paid codes

🎯 MARKETING ATTRIBUTION
Podcast campaign (PODCAST30): $42.00
Launch list (LAUNCH50): High engagement, building list
Total attributed revenue: $42.00

💡 INSIGHTS
- LAUNCH50 driving trial conversions (good for list building)
- PODCAST30 has 3x redemptions vs other 30% codes
- Consider extending PODCAST30 expiry
```

---

## Customer Support Scenarios

### Example 1: Lost Download Link

**Customer email:** "I bought your book yesterday but can't find the download link!"

```
You: "Customer lost download link, email is sarah@example.com"

Claude: [Uses /customer-lookup]
👤 CUSTOMER FOUND

Name: Sarah Johnson
Email: sarah@example.com
Customer since: 2026-01-05
Location: Portland, OR, United States
Total spent: $4.99 USD (1 order)

📦 ORDER HISTORY
1. Order #12847 - $4.99 USD - 2026-01-05 ✅ Paid
   Product: "This Wasn't in the Brochure" - Main Book
   Discount: LAUNCH50 (50% off)

Should I resend the receipt with download links?
```

```
You: "Yes, resend receipt for order #12847"

Claude: [Uses /resend-receipt]
✅ Receipt Resent Successfully

Order: #12847
Customer: Sarah Johnson
Email: sarah@example.com
Product: "This Wasn't in the Brochure" - Main Book
Sent at: 2026-01-06 14:35:22 UTC

📧 Email contains:
- PDF download link
- Receipt PDF
- Access to customer portal

⏰ If Sarah doesn't receive it in 5 minutes:
1. Check spam/junk folder
2. Search for "lemonsqueezy.com" sender
3. Contact support@lemonsqueezy.com if still missing
```

---

### Example 2: Accidental Double Purchase

**Customer email:** "I accidentally bought the book twice! Can you refund one purchase?"

```
You: "Customer bought twice by accident, email is mike@example.com, refund the duplicate order"

Claude: [Uses /customer-lookup]
👤 CUSTOMER FOUND

Name: Mike Chen
Email: mike@example.com
Customer since: 2026-01-06
Location: Sydney, Australia
Total spent: $9.98 AUD (2 orders)

📦 ORDER HISTORY
1. Order #12850 - $4.99 AUD - 2026-01-06 10:15 AM ✅ Paid
   Product: "This Wasn't in the Brochure" - Main Book
2. Order #12851 - $4.99 AUD - 2026-01-06 10:16 AM ✅ Paid
   Product: "This Wasn't in the Brochure" - Main Book

Both orders within 1 minute - likely accidental double purchase.
Should I refund order #12851 (the second one)?
```

```
You: "Yes, refund order #12851"

Claude: [Uses /refund-order]
✅ REFUND PROCESSED

Order Number: #12851
Customer: Mike Chen (mike@example.com)
Refund Amount: $4.99 AUD (100% of order total)
Processed at: 2026-01-06 14:42:18 UTC

📧 Customer notification: Sent ✅
💳 Refund timeline: 5-10 business days to original payment method

⚠️ Note: Order #12850 (first purchase) remains active with full access.
```

---

### Example 3: Customer Needs Help Accessing Content

**Customer message:** "I purchased but the download link says 'expired'"

```
You: "Customer says download link expired, order #12905"

Claude: [Uses /customer-lookup]
👤 CUSTOMER FOUND (via order #12905)

Name: Emma Rodriguez
Email: emma@example.com
Customer since: 2026-01-05
Location: Austin, TX, United States
Total spent: $14.97 USD (3 orders)

📦 ORDER #12905
Status: ✅ Paid
Product: "This Wasn't in the Brochure" - Premium Bundle
Purchase date: 2026-01-05 09:23 AM
Discount: None

🔗 Download links in Lemon Squeezy don't expire - customer may be clicking old email.

Recommendation: Resend fresh receipt with current download links.
```

```
You: "Resend receipt for order #12905"

Claude: [Uses /resend-receipt]
✅ Receipt Resent Successfully

Order: #12905
Customer: Emma Rodriguez
Email: emma@example.com
Product: "This Wasn't in the Brochure" - Premium Bundle
Sent at: 2026-01-06 15:10:33 UTC

📧 Fresh email sent with:
- Current download links (don't expire)
- Access to customer portal at lemonsqueezy.com
- PDF receipt

💡 TIP: Recommend Emma bookmark the customer portal link for permanent access.
```

---

## Weekly Business Review

### Scenario: Every Monday, review sales performance and marketing attribution

```
You: "Show me the sales dashboard for this week"

Claude: [Uses /sales-dashboard]
📊 SALES DASHBOARD
Period: All-time (filtered display shows last 7 days)
Store: This Wasn't in the Brochure

💰 REVENUE SUMMARY
Total Revenue: $892.43 USD
Total Orders: 178
Average Order Value: $5.01

📈 RECENT ACTIVITY
Today: 6 orders ($29.94)
This week: 45 orders ($225.15)
This month: 178 orders ($892.43)

🔥 TOP PRODUCTS
1. "This Wasn't in the Brochure" - Main Book - 145 sales ($724.55)
2. "This Wasn't in the Brochure" - Premium Bundle - 28 sales ($139.72)
3. "This Wasn't in the Brochure" - Chapter Sample (Free) - 5 downloads ($0.00)

🌍 TOP COUNTRIES
1. United States - 98 orders (55%)
2. Australia - 52 orders (29%)
3. United Kingdom - 18 orders (10%)
4. Canada - 10 orders (6%)

🕐 RECENT ORDERS (Last 10)
1. Order #13052 - $4.99 - Jane Smith - 2 hours ago ✅
2. Order #13051 - $4.99 - Alex Wong - 3 hours ago ✅
3. Order #13050 - $4.99 - Maria Garcia - 5 hours ago ✅
...
```

```
You: "Compare discount code performance - which marketing channels are working?"

Claude: [Uses /discount-analytics]
📊 DISCOUNT CODE ANALYTICS

🏆 TOP PERFORMING CODES (by revenue)

1. PODCAST30 (Podcast interviews)
   📊 67 redemptions
   💰 $234.43 revenue
   📈 Average order: $3.50
   💡 Best revenue per redemption
   🎯 ROI: Excellent - recommend more podcast appearances

2. EMAIL30 (Email newsletter)
   📊 45 redemptions
   💰 $157.55 revenue
   📈 Average order: $3.50
   💡 Consistent performer

3. LAUNCH50 (Launch list - 100% off)
   📊 100 redemptions (100% of max)
   💰 $0.00 revenue
   ⚠️ Max redemptions reached - code expired
   💡 High conversion to email list (building audience)

4. REDDIT20 (Reddit posts)
   📊 12 redemptions
   💰 $47.52 revenue
   📈 Average order: $3.96
   💡 Lower usage but higher average order value

5. YOUTUBE25 (YouTube sponsors)
   📊 8 redemptions
   💰 $29.92 revenue
   📈 Average order: $3.74
   ⚠️ Underperforming - reconsider YouTube spend

📈 TREND ANALYSIS
Week over week:
- PODCAST30: +23 redemptions (growth accelerating)
- EMAIL30: +12 redemptions (steady growth)
- REDDIT20: +3 redemptions (slow growth)
- YOUTUBE25: +1 redemption (declining)

🎯 MARKETING ATTRIBUTION
Total discounted revenue: $469.42
Average discount: 30%
Full-price orders: 46 ($229.54 revenue)

💡 RECOMMENDATIONS
1. ✅ Double down on podcast interviews (best ROI)
2. ✅ Continue email marketing (steady performance)
3. ⚠️ Test different Reddit communities (low volume)
4. ❌ Pause YouTube sponsorships (poor ROI)
5. 💡 Create AFFILIATE30 for affiliate program
```

---

## Pre-Launch Testing

### Scenario: Testing discount codes before public launch

```
You: "Create a test discount code TEST100 for 100% off, limit 5 uses, expires in 1 day"

Claude: [Uses /create-discount-code]
✅ Discount Code Created
Code: TEST100
Type: 100% off
Max uses: 5 (0 used so far)
Expires: 2026-01-07 23:59:59 UTC
Status: Published ✅

⚠️ Test Code Checklist:
1. ✅ Code created
2. ⬜ Test checkout with code
3. ⬜ Verify email delivery
4. ⬜ Test download links
5. ⬜ Delete test orders (if needed)
6. ⬜ Delete TEST100 code after testing

Next: Visit your checkout URL and test the purchase flow.
```

**After testing:**

```
You: "Show sales for today - need to clean up test orders"

Claude: [Uses /sales-dashboard]
📊 SALES DASHBOARD
...
🕐 RECENT ORDERS (Last 10)
1. Order #13055 - $0.00 - adrian@adrianwedd.com - 5 min ago ✅ (TEST100)
2. Order #13054 - $0.00 - adrian@adrianwedd.com - 10 min ago ✅ (TEST100)
3. Order #13053 - $0.00 - test@example.com - 15 min ago ✅ (TEST100)

Found 3 test orders using TEST100 code.
```

```
You: "Refund all 3 test orders"

Claude: [Can use /refund-order three times, or you manually clean up in dashboard]

💡 For bulk test cleanup, use Lemon Squeezy dashboard:
Orders > Filter by discount code "TEST100" > Bulk actions > Refund

Then delete TEST100 discount code:
Discounts > TEST100 > Delete
```

---

## Affiliate Program Management

### Scenario: Setting up affiliate discount codes

```
You: "Create discount codes for 3 affiliates: JANE20 for Jane Smith (20% off, unlimited), MIKE25 for Mike Chen (25% off, unlimited), SARAH15 for Sarah Johnson (15% off, unlimited), all expire in 90 days"

Claude: [Uses /create-discount-code three times]

✅ Created JANE20
✅ Created MIKE25
✅ Created SARAH15

All codes:
- Published and ready to use
- Expire: 2026-04-06
- Unlimited redemptions
- Tracking available via /discount-analytics

💡 Affiliate Tracking Setup:
1. Give each affiliate their unique code
2. Run /discount-analytics weekly to track performance
3. Calculate commissions: 20% of attributed revenue
4. Pay affiliates monthly based on redemptions
```

**One month later:**

```
You: "Show affiliate performance for JANE20, MIKE25, and SARAH15"

Claude: [Uses /discount-analytics]
📊 DISCOUNT CODE ANALYTICS (Affiliate Codes)

1. JANE20 (Jane Smith)
   📊 34 redemptions
   💰 $135.92 revenue
   📈 Average order: $4.00
   💵 Affiliate commission (20%): $27.18

2. MIKE25 (Mike Chen)
   📊 18 redemptions
   💰 $67.41 revenue
   📈 Average order: $3.75
   💵 Affiliate commission (20%): $13.48

3. SARAH15 (Sarah Johnson)
   📊 9 redemptions
   💰 $38.12 revenue
   📈 Average order: $4.24
   💵 Affiliate commission (20%): $7.62

📊 TOTAL AFFILIATE PROGRAM
Total redemptions: 61
Total revenue: $241.45
Total commissions owed: $48.29

💡 Top performer: Jane Smith (JANE20)
Recommendation: Provide Jane with additional promotional materials
```

---

## Holiday Sales Campaign

### Scenario: Running a Black Friday sale

```
You: "Create BLACKFRIDAY50 for 50% off, limit 500 uses, expires November 27 at midnight"

Claude: [Uses /create-discount-code]
✅ Discount Code Created
Code: BLACKFRIDAY50
Type: 50% off
Max uses: 500 (0 used so far)
Expires: 2026-11-27 23:59:59 UTC
Status: Published ✅

🎯 Campaign Planning:
- Share code in: email blast, social media, website banner
- Monitor hourly with /sales-dashboard
- Track attribution with /discount-analytics
- Consider extending if redemptions slow
```

**Black Friday morning:**

```
You: "How's the Black Friday sale going?"

Claude: [Uses /discount-analytics]
📊 DISCOUNT CODE ANALYTICS

BLACKFRIDAY50
📊 287 redemptions (57% of 500 max)
💰 $715.50 revenue (50% discount applied)
📈 Trending: 47 redemptions in last hour
⚠️ Warning: High redemption rate - may hit limit by end of day

💡 Recommendation:
If trending continues, code will max out at ~2 PM.
Consider increasing max_redemptions to 1000.
```

```
You: "Sales are going well! Are we going to hit the limit?"

Claude: Based on current trends (47 redemptions/hour), you'll reach 500 redemptions around 2 PM today.

Options:
1. Let it max out (creates urgency: "only 213 codes left!")
2. Increase limit to 1000 (extend opportunity)
3. Create BLACKFRIDAY50-EXTENDED for late buyers

What would you like to do?
```

---

## Handling Chargebacks

### Scenario: Customer disputes charge with bank

**Lemon Squeezy notification:** "Chargeback received for Order #13100"

```
You: "Lookup order #13100 - we received a chargeback"

Claude: [Uses /customer-lookup via order number]
👤 CUSTOMER FOUND (via order #13100)

Name: Robert Taylor
Email: robert@example.com
Customer since: 2026-01-03
Location: London, United Kingdom
Total spent: $4.99 USD (1 order)

📦 ORDER #13100
Status: ⚠️ Disputed (Chargeback)
Product: "This Wasn't in the Brochure" - Main Book
Purchase date: 2026-01-03 11:42 AM
Payment method: Credit card (Visa ending in 4242)

⚠️ CHARGEBACK NOTICE
Reason: "Unrecognized charge"
Chargeback fee: $15 (charged by payment processor)

💡 RECOMMENDED ACTIONS:
1. Gather evidence: order confirmation, download logs, IP address
2. Lemon Squeezy handles chargeback disputes automatically
3. Check Lemon Squeezy dashboard for dispute status
4. Access to product may be automatically revoked

Note: Do not issue manual refund - chargeback process is separate.
```

---

## End-of-Month Reporting

### Scenario: Generating monthly revenue report for taxes/accounting

```
You: "Give me a complete sales summary for January 2026"

Claude: [Uses /sales-dashboard + /discount-analytics]

📊 MONTHLY SALES REPORT - JANUARY 2026
Store: This Wasn't in the Brochure

💰 REVENUE SUMMARY
Gross Revenue: $892.43 USD
Discounts Applied: -$356.97 USD
Net Revenue: $535.46 USD

Total Orders: 178
Average Order Value: $5.01
Refunds Issued: 3 orders ($14.97)
Net Orders: 175

📈 PRODUCT BREAKDOWN
1. Main Book (145 sales): $724.55
2. Premium Bundle (28 sales): $139.72
3. Free Chapter Sample (5 downloads): $0.00

🎯 MARKETING ATTRIBUTION
PODCAST30: $234.43 (44% of net revenue)
EMAIL30: $157.55 (29%)
LAUNCH50: $0.00 (list building - 100 conversions)
Other codes: $143.48 (27%)

🌍 GEOGRAPHIC BREAKDOWN
United States: $490.87 (55%)
Australia: $259.81 (29%)
United Kingdom: $89.24 (10%)
Canada: $52.51 (6%)

📊 GROWTH METRICS
Week 1: 30 orders ($149.50)
Week 2: 45 orders ($225.15)
Week 3: 58 orders ($290.02)
Week 4: 45 orders ($227.76)

💡 KEY INSIGHTS
- Best performing week: Week 3 (launch momentum)
- Top marketing channel: Podcast interviews (PODCAST30)
- Geographic concentration: 84% from US/AU
- Average discount: 40% (consider testing lower discounts)
```

---

## Advanced: Bulk Customer Support

### Scenario: Multiple customers from same podcast need help

**Podcast host mentions:** "10 listeners messaged me saying they can't find download links"

```
You: "Show me all orders using PODCAST30 from today"

Claude: [Uses /sales-dashboard]
📊 SALES DASHBOARD
...
🕐 RECENT ORDERS (filtered by PODCAST30)
1. Order #13200 - alice@example.com - 1 hour ago ✅
2. Order #13199 - bob@example.com - 1 hour ago ✅
3. Order #13198 - carol@example.com - 2 hours ago ✅
...
10. Order #13191 - jane@example.com - 3 hours ago ✅

All orders paid successfully. Download links sent at purchase time.

💡 Likely issue: Email delay or spam filtering
Recommendation: Resend receipts for all 10 orders
```

```
You: "Resend receipts for orders #13200 through #13191"

Claude: [Would use /resend-receipt 10 times - in practice, bulk resend via dashboard is faster]

💡 For bulk operations, use Lemon Squeezy dashboard:
Orders > Filter by "PODCAST30" + "Today" > Select all 10 > Bulk actions > Resend receipts

Alternatively, I can resend them one by one if you'd like.
Which would you prefer?
```

---

These examples show real-world scenarios where the Lemon Squeezy skills save significant time and streamline operations. Each skill integrates naturally into your daily workflow.
