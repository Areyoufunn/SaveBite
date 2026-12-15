# Kontrak Data

## Order
- id: bigint
- buyer_id: bigint
- seller_id: bigint
- listing_id: bigint
- status: enum(pending_payment, paid, ready_for_pickup, completed, cancelled, expired, refunded, disputed)
- total_amount: decimal(12,2)
- platform_fee: decimal(12,2)
- seller_payout: decimal(12,2)
- pickup_code: string(6)
- pickup_qr_path: string
- pickup_window_start: datetime
- pickup_window_end: datetime
- paid_at: datetime nullable
- completed_at: datetime nullable

## Listing
- id, seller_id, category_id, title, slug, description
- original_price, discount_price
- quantity, quantity_remaining
- pickup_window_start, pickup_window_end
- best_before
- is_halal: boolean
- allergens: json
- storage_instruction: text
- quality_checklist: json
- status: enum(draft, active, sold_out, expired, hidden)

## Review
- id, order_id, listing_id, seller_id, buyer_id
- rating_overall: tinyint (1-5)
- rating_freshness, rating_match, rating_packaging, rating_pickup, rating_value
- text: text
- status: enum(pending, published, rejected)
- sentiment: enum(positive, neutral, negative) nullable
- aspects: json nullable