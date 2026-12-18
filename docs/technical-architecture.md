# Technical architecture

## Today: the live app (Base44, low-code)
The app is built and hosted on [Base44](https://base44.com). It stores makers, Rawis, stories, passports, orders and the ledger in the platform's database, serves Arabic and English pages with right-to-left layout, and runs the dashboard.

## Target flow
```mermaid
flowchart LR
  A[QR on product or stall] --> B[Maker page<br/>story audio + text]
  B --> C[Stamp credited to Rawi]
  C --> D{5 stamps?}
  D -->|yes| E[Season Box]
  D -->|no| F[Single order]
  E --> G[Order]
  F --> G
  G --> H[WhatsApp chat with maker<br/>opt-in]
  G --> I[Ledger 85 / 10 / 5]
  I --> J[Dashboard: funnel and earnings]
  H --> K[Seasonal drops and invitations]
```

## Components
| Component | Today | Target |
|---|---|---|
| Story pages | Text and recorded audio | Audio with captions, offline-friendly |
| Rawi Studio | Browser recording with a consent box | Consent form capture and storage |
| Passport | Stamps per visitor | Same, with anti-duplicate checks |
| Orders | Order record and prefilled chat | Payment link and delivery option |
| Messaging | Prefilled chat | WhatsApp Business with opt-in log |
| Ledger | Computed split | Payout reports for makers and Rawis |
| Dashboard | Funnel and earnings | Export and API |

## Data model (simplified)
| Entity | Key fields |
|---|---|
| Maker | name, place, product, price, story text, audio, consent record |
| Rawi | name, age confirmation, earnings |
| Visitor | anonymous id, stamps, opt-in, phone (if consented) |
| Order | visitor, maker, items, amount, Rawi, time |
| Ledger entry | order, maker share, Rawi share, platform, youth fund |

## Non-functional goals
Fast on mobile data; Arabic first with correct right-to-left layout; works without login for visitors; minimal personal data [C10].
