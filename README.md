# RAHIL MOBILE PARTS — Android source v0.8.0

Android source project for the Rahil Mobile Parts shop. Built with Kotlin, Jetpack Compose, and Room local database.

## Included in this source
- Dark black/red interface
- Pashto, Dari, and English labels
- Single owner login (initial PIN: `1234`)
- Local inventory with item name, color, purchase price, sale price, and quantity
- Sales with paid amount and outstanding balance
- Stock deduction on sale
- Return records with stock restoration and a guard against returning more units than have been sold (net of earlier returns)
- Damaged-stock records and purchase-cost loss tracking
- Debt-payment records, limited to the calculated outstanding balance for that product
- Summary metrics for sales, debt, payments, returns, damage, estimated profit, and stock cost
- Room database migrations through schema version 3

## v0.8 accounting safeguards
- A sale is rejected if the paid amount exceeds the sale total; it is no longer silently truncated.
- Returns are rejected when the requested quantity exceeds the product's remaining sold quantity.
- Debt payments are rejected when they exceed the outstanding balance calculated for that product.
- Outstanding debt summary subtracts returns and recorded debt payments, and never displays below zero.
- Sales summary is net of recorded returns.

## Important limitations — read before real shop use
- This is source code, **not a verified APK**. It has not been compiled or tested on a physical Android device in this environment because Android SDK / Android Studio / Gradle are unavailable here.
- The initial owner PIN is `1234`. Change it before real business use. A secure PIN-change flow and stronger credential storage are still required.
- Data is stored locally on this device. Cross-device synchronization and cloud backup are not implemented.
- Debt tracking is product-level, not customer-wise. Customer ledgers, staff accounts/permissions, report export/printing, and backup/restore are not implemented.
- Returns of previously paid sales need a separate refund workflow; this version reduces sales/debt totals but does not record cash refunds.
- Estimated profit is a simplified estimate based on recorded sale/return margins and damage cost; it is not a full cashflow/accounting ledger.

## Build
Open this folder in Android Studio (Giraffe or newer), allow Gradle sync, then select **Build > Build Bundle(s) / APK(s) > Build APK(s)**.

Application ID: `com.rahil.mobileparts`
Minimum Android: 8.0 (API 26)
Target SDK: 35
Version: 0.8.0
