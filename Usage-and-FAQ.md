# Usage and FAQ

## Step-by-Step Guide

1. **Snap:** Capture a receipt with CameraX, import from Android's photo picker, or load **Demo**. Always double-check OCR output—printed receipts vary widely and OCR can misread prices or confuse a subtotal with a line item.
2. **Assign:** Pick diners from your saved favorites. Assign an item to one diner, split evenly or by weight, or split by quantity. Add or edit any missed items directly.
3. **Split & Share:** Review tax, discounts, service charge, tip, and per-person totals. Share either plain text or a rendered PNG image via Android's share sheet, and save the bill to searchable local history.

## Split Math Rules

- All amounts are calculated in **integer cents** to avoid floating-point rounding drift.
- **Extra tip** defaults to **10%** of the discounted item subtotal, or **0%** when a service charge is already present.
- **Tax and discounts** are always distributed proportionally.
- **Service charge and tip** can be split evenly or proportionally.
- Proportional calculations reserve a share for unassigned items and clearly display any **remaining unassigned balance**.

## Privacy & FAQ

**Are my receipt photos uploaded to a server?**  
No. OCR runs completely on-device via bundled ML Kit. Temporary camera captures are deleted immediately after scanning, and imported photos are read through Android's photo picker.

**Are saved bills backed up to Google Drive?**  
No. `allowBackup="false"` and `fullBackupContent="false"` keep favorites, settings, payment details, and up to 30 saved bills strictly on-device.

**Does BillSplit transfer money?**  
No. Payment links open your chosen external payment provider; BillSplit does not process payments or verify settlement.