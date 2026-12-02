# SomRent Property Cloud

Enterprise property governance, notarized title deed verification, mobile escrow, and tenancy management platform tailored for Somaliland real estate (Hargeisa, Berbera, Borama, Burao, Erigavo, and Las Anod).

---

## Overview

**SomRent Property Cloud** connects verified landlords, certified property agencies, diaspora investors, diplomatic missions, and residential or commercial tenants in a unified ecosystem. Built with domain-specific workflows for Somaliland's property market, the platform integrates municipal cadastral deed verification, multi-currency pricing (`USD` and `SLSH`), mobile money escrow (`Zaad` and `e-Dahab`), and bilingual/sharia-compliant lease governance.

---

## Core Modules & Views

1. **Home & Executive Search (`HomeView`)**
   - Hero search by city/district (Jigjiga Yar, Shacabka, Port Maritime, 26 June, Ibrahim Koodbuur, Amoud Valley), property category, and price range.
   - Live Cadastral QR Deed Scanner preview and featured verified properties.
   - Regional trust metrics, escrow safeguards, and diaspora asset protection highlights.

2. **Verified Property Marketplace (`MarketplaceView`)**
   - Multi-faceted filtering by city, category (`Villa`, `Apartment`, `Duplex`, `Office`), bedroom count, furnishing level, and monthly budget.
   - Instant currency toggle between **USD ($)** and **Somaliland Shilling (SLSH)** at the live reference rate (`1 USD = 8,500 SLSH`).
   - Verification badges showing Ministry of Public Works & Housing cadastral deed numbers (e.g., `SLD-9942`, `BER-8819`).

3. **Property Detail & Inspection Booking (`PropertyDetailView`)**
   - High-resolution architectural gallery (hero, master suite, kitchen, courtyard, and aerial views).
   - Infrastructure resilience specifications (Hybrid Solar Inverter arrays, Li-ion storage, borehole water reservoirs, perimeter security, and fiber readiness).
   - Proximity matrix to key hubs (Egal International Airport, Downtown City Center, General Hospital, and UN/Diplomatic compounds).
   - Direct escrow reservation, viewing scheduler, and interactive **Deed QR Verification Scanner** (`DeedQrScannerOverlay`).

4. **Owner & Portfolio Governance Dashboard (`OwnerDashboardView`)**
   - Real-time portfolio KPIs: gross rental yield, occupancy rate, escrow balance, and municipal land tax compliance.
   - Automated rent collection ledger tracking **Telesom Zaad**, **Somtel e-Dahab**, **Dahabshiil Bank**, and **Premier Bank Swift** settlements.
   - Maintenance dispatch tracker and unit-level occupancy breakdown.

5. **Property Onboarding & Cadastral Registration (`AddListingView`)**
   - Guided multi-step wizard for registering single-family compounds or multi-unit residential/commercial buildings.
   - Sub-unit floorplan builder, municipal title deed upload, utility resilience checklist, and escrow payout configuration.

6. **Tenant Resident Portal (`TenantPortalView`)**
   - One-click mobile money rent settlement via **Zaad (`*880#`)** or **e-Dahab (`*110#`)** USSD push prompts.
   - Utility telemetry & prepaid **Sompower** / **Hargeisa Water Agency** meter tracking.
   - Maintenance ticket submission and live contractor dispatch progress.

7. **Digital Tenancy Agreement & Notary Vault (`TenancyAgreementView`)**
   - Formal bilateral lease contract structured under Somaliland Tenancy & Property Law.
   - Interactive clause inspection, cryptographic digital signature capture, witness attestation, and downloadable notarized certificate.

---

## Tech Stack

- **Frontend Framework:** React 19 + TypeScript
- **Build Tool:** Vite 8
- **Styling:** Tailwind CSS v4 (`@tailwindcss/vite`) with custom Material-inspired surface tokens
- **Typography:** `Manrope` (Headlines), `Inter` (Body/UI), `JetBrains Mono` (Cadastral IDs, USSD codes, and Ledger hashes)
- **Icons:** Material Symbols Outlined & Lucide React

---

## Project Structure

```text
├── index.html                           # Entry HTML with fonts & metadata
├── metadata.json                        # Application metadata & capabilities
├── package.json                         # Dependencies and scripts
├── tsconfig.json                        # TypeScript configuration
├── vite.config.ts                       # Vite bundler configuration
└── src/
    ├── App.tsx                          # Root state, navigation router, & screen switcher
    ├── index.css                        # Tailwind v4 theme variables & design tokens
    ├── main.tsx                         # React DOM mount point
    ├── types/
    │   └── index.ts                     # TypeScript interfaces (Property, Transactions, Tickets)
    ├── data/
    │   └── mockData.ts                  # Curated Somaliland properties, FX helper, & ledger data
    ├── components/
    │   ├── Header.tsx                   # Top navigation bar, currency toggle, & notifications
    │   ├── Footer.tsx                   # Regional links, regulatory compliance, & contact info
    │   └── DeedQrScannerOverlay.tsx     # Interactive Ministry Cadastre QR verification modal
    └── views/
        ├── HomeView.tsx                 # Landing screen & executive search
        ├── MarketplaceView.tsx          # Filterable property directory
        ├── PropertyDetailView.tsx       # Deep-dive listing & booking engine
        ├── OwnerDashboardView.tsx       # Landlord financials & Zaad/e-Dahab ledger
        ├── AddListingView.tsx           # Multi-step property & deed onboarding wizard
        ├── TenantPortalView.tsx         # Resident payments, utility meters, & maintenance
        └── TenancyAgreementView.tsx     # Smart lease contract & e-signature execution
```

---

## Getting Started

### Prerequisites

- **Node.js** v20+
- **npm** v9+

### Installation & Local Development

1. **Install dependencies:**
   ```bash
   npm install
   ```

2. **Start the development server (runs on port 3000):**
   ```bash
   npm run dev
   ```

3. **Type-check the project:**
   ```bash
   npm run lint
   ```

4. **Build for production:**
   ```bash
   npm run build
   ```
