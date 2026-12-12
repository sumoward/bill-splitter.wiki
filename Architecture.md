# Architecture

BillSplit separates Compose UI from OCR scanning, receipt parsing, integer-cent split calculations, and app-private persistence.

## Processing Pipeline

```mermaid
flowchart LR
    CAM["CameraX / Photo Picker / Demo"] --> OCR["ReceiptOcrScanner (On-Device ML Kit)"]
    OCR --> PARSER["ReceiptParser"]
    PARSER --> VM["BillSplitterViewModel"]
    VM --> CALC["SplitCalculator (Integer Cents)"]
    CALC --> UI["Jetpack Compose Screens (Snap / Assign / Split / History)"]
    VM --> STORE["BillHistoryStore · FavoritesStore · SettingsStore"]
    CALC --> EXPORT["SummaryExport (Text) & SummaryImageRenderer (PNG via FileProvider)"]
```

## Package Breakdown (`com.billsplitter.app`)

| Package / File | Responsibility |
| --- | --- |
| `MainActivity.kt` | Single-activity Compose entry point with predictive back support |
| `ui/BillSplitterApp.kt`, `BillSplitterViewModel.kt`, `ui/screens/`, `ui/theme/` | Material 3 Compose screens and state coordination for Snap, Assign, Split, and History |
| `data/ReceiptOcrScanner.kt`, `ReceiptParser.kt` | Bundled on-device ML Kit text recognition (`16.0.1`) and heuristic line-item/total parsing |
| `data/SplitCalculator.kt`, `BillInsights.kt` | Exact integer-cent calculation of subtotals, proportional tax/discounts, service charges, tips, and remaining balances |
| `data/BillHistoryStore.kt`, `FavoritesStore.kt`, `SettingsStore.kt`, `LocalWrites.kt` | App-private persistence for up to 30 saved bills, favorite diners, and preferences (`allowBackup="false"`) |
| `data/SummaryExport.kt`, `SummaryImageRenderer.kt`, `PaymentLinks.kt` | Text and cached PNG summary generation shared via read-only `FileProvider` URIs, plus external payment link builders |
| `model/BillModels.kt` | Immutable models for bills, items, diners, assignments, and summaries |

## Unit Tests (`app/src/test/java/com/billsplitter/app/data/`)

- `ReceiptParserTest.kt`
- `SplitCalculatorTest.kt`
- `MoneyAndPaymentTest.kt`
- `BillInsightsTest.kt`
- `LocalWritesTest.kt`
- `TemporaryCaptureTest.kt`