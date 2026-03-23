# expert-bassoon-happiness
payment service demo

The service processes a checkout request containing:
- amount (order value before discount)
- cardValid (boolean indicating whether the card is valid)

The service must:
- Apply discounts based on the order amount
  - 0–500 → no discount
  - 501–1000 → 10% discount
  - above 1000 → 15% discount
- Calculate the final price after the discount.
- Determine the payment result:
  - If the card is invalid → DECLINED
- If the card is invalid → DECLINED
- If the final price exceeds 5000 → MANUAL_REVIEW
- Otherwise → APPROVED

The service must reject requests where the amount is less than or equal to zero.   
