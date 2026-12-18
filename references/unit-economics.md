# Unit economics

## Formulas (per delivered order)

```
Landed cost      = product + inbound shipping + duty/import VAT not recovered + packaging
Revenue (net)    = price ÷ 1.05 (strip VAT if VAT-registered)
Variable costs   = landed cost + last-mile delivery + payment/COD fee + platform/app fees
                   + returns allowance + RTO allowance
Contribution     = revenue − variable costs                (before ads)
CPA (ads)        = ad spend ÷ delivered orders            (not placed orders)
Profit/order     = contribution − CPA
Break-even ROAS  = revenue ÷ contribution                 (ad-attributed revenue / ad spend)
```

## COD and RTO

COD is still common in the UAE/GCC. **RTO** (return to origin — refused or undelivered COD)
costs two-way shipping and ties up stock. Model:

```
RTO cost per delivered order = (RTO rate ÷ (1 − RTO rate)) × (outbound + return shipping + handling)
```
Reduce RTO: WhatsApp/phone order confirmation, address verification, prepaid discounts, faster
delivery, block repeat refusers.

## Worked example (illustrative only)

Price AED 149 incl. VAT → net 141.90. Landed cost 35. Delivery 18. COD/payment fee 5.
Returns allowance 5. RTO 20% with 36 two-way + 4 handling → (0.2/0.8)×40 = 10.
Contribution = 141.90 − (35+18+5+5+10) = 68.90. If CPA = 55 → profit 13.90/order (≈9%).
Break-even ROAS = 141.90 ÷ 68.90 ≈ 2.06. Small CPA changes flip profit — test before scaling.

## Rules

Use **delivered** orders; include all fees; model best/base/worst; re-run weekly with real data.
