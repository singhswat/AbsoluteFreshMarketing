# Marketing Module - Deployment Guide

## What's Been Built

Complete self-service influencer marketing platform:

### Influencer Side
1. **Public signup** - Auto-approved, instant access
2. **Login & dashboard** - Track performance, create coupons
3. **Coupon creation** - Custom codes with ceiling validation
4. **QR codes** - Generated on-demand for offline promotion
5. **Performance tracking** - Orders, revenue, commission tier

### Admin Side
1. **Marketing admin panel** - View all influencers & coupons
2. **Ceiling adjustment** - Raise/lower discount limits per influencer
3. **Analytics dashboard** - Orders, revenue from marketing channel

## Deployment Steps

### Step 1: Deploy SQL Schema

```bash
# Connect to Supabase dev project
# Copy contents of sql/04_marketing_schema.sql
# Run in Supabase SQL Editor
```

This creates 10 new tables + extends `orders` table with coupon tracking.

### Step 2: Upload to Hostinger

Upload entire `marketing/` folder to:
```
dev.absolutefreshfood.com/marketing/
```

Folder structure:
```
public_html/
  dev/
    pages/          ← existing sales ops
    marketing/      ← new module
      signup.html
      login.html
      dashboard.html
      admin.html
      README.md
```

### Step 3: Test the Flow

**Influencer Registration:**
1. Visit: dev.absolutefreshfood.com/marketing/signup.html
2. Fill form (name, email, Instagram handle, city)
3. Auto-approved instantly
4. Login at /marketing/login.html
5. Create coupon: Code PRIYA20, Discount 20%, Days 30
6. System validates against ceiling (default 25%)
7. QR code generated automatically

**Admin Review:**
1. Login to sales ops as admin
2. Visit: dev.absolutefreshfood.com/marketing/admin.html
3. See all influencers + their stats
4. Adjust ceiling: Priya → 30% (reward high performer)
5. View all coupons in system

### Step 4: Integration Testing

**D2C Order Flow:**
```
Customer adds product to cart
  ↓
Applies coupon PRIYA20 at checkout
  ↓
Order created with:
  - coupon_id = [UUID]
  - discount_amount = 20% of order
  - customer_email, customer_phone
  - outlet_id = null (D2C order)
  ↓
Driver sees order in pending deliveries
  ↓
After delivery:
  - Influencer total_orders +1
  - Influencer total_revenue += order value
  - Commission calculated (₹30-75 based on tier)
```

## Key Features Working

✅ Self-service signup (no approval wait)
✅ Coupon creation with ceiling enforcement
✅ QR code generation (client-side, instant)
✅ Performance tracking (orders, revenue)
✅ Admin ceiling adjustment
✅ Commission tier display (₹30/₹50/₹75)
✅ Short link system (af.in/code - hardcoded)

## NOT Yet Built (Phase 2)

❌ Content approval workflow
❌ Sample request system
❌ WhatsApp notifications
❌ Campaign management UI
❌ Automated commission payouts
❌ TDS calculation
❌ Advanced analytics

## Commission Calculation (Manual for Now)

Run this SQL monthly on 5th:

```sql
INSERT INTO commissions (influencer_id, month, orders_delivered, total_revenue, tier, rate_per_order, commission_amount, net_payout)
SELECT 
  i.id,
  DATE_TRUNC('month', CURRENT_DATE - INTERVAL '1 month') as month,
  COUNT(DISTINCT o.id) as orders_delivered,
  SUM(oi.kg_ordered * oi.unit_price) as total_revenue,
  CASE 
    WHEN COUNT(DISTINCT o.id) >= 31 THEN 'gold'
    WHEN COUNT(DISTINCT o.id) >= 11 THEN 'silver'
    ELSE 'bronze'
  END as tier,
  CASE 
    WHEN COUNT(DISTINCT o.id) >= 31 THEN 75
    WHEN COUNT(DISTINCT o.id) >= 11 THEN 50
    ELSE 30
  END as rate_per_order,
  CASE 
    WHEN COUNT(DISTINCT o.id) >= 31 THEN COUNT(DISTINCT o.id) * 75
    WHEN COUNT(DISTINCT o.id) >= 11 THEN COUNT(DISTINCT o.id) * 50
    ELSE COUNT(DISTINCT o.id) * 30
  END as commission_amount,
  CASE 
    WHEN COUNT(DISTINCT o.id) >= 31 THEN COUNT(DISTINCT o.id) * 75
    WHEN COUNT(DISTINCT o.id) >= 11 THEN COUNT(DISTINCT o.id) * 50
    ELSE COUNT(DISTINCT o.id) * 30
  END as net_payout
FROM influencers i
JOIN coupons c ON c.influencer_id = i.id
JOIN orders o ON o.coupon_id = c.id AND o.status = 'delivered'
  AND DATE_TRUNC('month', o.date) = DATE_TRUNC('month', CURRENT_DATE - INTERVAL '1 month')
JOIN order_items oi ON oi.order_id = o.id
GROUP BY i.id
ON CONFLICT (influencer_id, month) DO UPDATE
SET orders_delivered = EXCLUDED.orders_delivered,
    total_revenue = EXCLUDED.total_revenue,
    tier = EXCLUDED.tier,
    commission_amount = EXCLUDED.commission_amount,
    net_payout = EXCLUDED.net_payout;
```

## URLs After Deployment

**Public:**
- Signup: https://dev.absolutefreshfood.com/marketing/signup.html
- Login: https://dev.absolutefreshfood.com/marketing/login.html

**Protected:**
- Influencer Dashboard: https://dev.absolutefreshfood.com/marketing/dashboard.html
- Admin Marketing Panel: https://dev.absolutefreshfood.com/marketing/admin.html

## Next Sprint Planning

**Immediate (Week 1):**
1. Deploy schema + files
2. Test with 2-3 real influencers
3. Validate commission calculation logic

**Short-term (Week 2-3):**
1. Set up af.in domain with redirect service
2. Build WhatsApp welcome message (Interakt API)
3. Add sample request form

**Medium-term (Month 2):**
1. Content approval workflow
2. Campaign management UI
3. Advanced analytics (ROI, conversion funnels)
4. Automated payouts via Razorpay

## Support

Questions? Check:
- `/marketing/README.md` - Feature documentation
- `/sql/04_marketing_schema.sql` - Database structure
- Source code comments in each HTML file
