Shippo labels no longer ship items a second time.

- **No double shipping.** If an order's items were already shipped another way, the app doesn't create a second shipment for the Shippo label. The label gets the status Label bought, shipped elsewhere.
- **Safer label checks.** A problem with the Shippo API token no longer marks all waiting orders as errors. They're checked again once the token works.
- **Clearer errors.** Problems with Send to Shippo, Check for labels now and Test connection show as red error messages.
