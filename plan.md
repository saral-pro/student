## Decisions from /grill-me (round 2)
- Checkout requires login; after login the user returns to Checkout.
- The cart stays in localStorage, so no items are lost.
- Checkout asks for name, address, phone and PIN code, with
  error messages for empty or wrong fields.
- Payment is a mock step; no card details are collected.
- Adding the same product again increases its quantity.
- Quantity cannot go below 1; a Remove button deletes the item.
- Empty cart shows "Your cart is empty" with a link to products.
- The site works with a keyboard, with visible focus outlines,
  alt text, form labels and good colour contrast.
- No online payment. Reviews and wishlist are future ideas, added
  only after the core pages are finished and tested.