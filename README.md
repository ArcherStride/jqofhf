> 🚀 **free trading signals — daily picks** — [start here](https://194-242-56-10.sslip.io/m/gh)

# QuantumInitium Ltd

Interactive portal for the holding structure and strategic participations of QuantumInitium Ltd. The application combines a visual ecosystem map with institutional dossiers, investor information, and an admin view for the planned LSE Main Market strategy.

## Features

- Interactive 3D ecosystem view of the parent holding, five subholdings, and underlying entities.
- Architecture overview with filters, search, detail cards, and relationships between participations.
- Institutional dossier reader with governance, capital structure, growth models, compliance, and IPO roadmap.
- Investor dashboard with share overview, cap table information, transactions, valuation scenarios, and ROI calculator.
- Admin dashboard for account selection, Investor and Shareholder management, subholding statuses, audit actions, and cap table export.
- Investor integrations with direct links to the official company domains.
- Firebase Authentication for login and registration with Firestore profiles.
- Secure account rules; only a server-issued Firebase custom claim grants admin rights.
- Demo login for local development when Firebase is not configured or explicitly enabled.
- Light/dark theme and responsive navigation for desktop and mobile screens.
- Animations, modals, notifications, and interactive financial visualizations.

## Tech stack

- React 19 and TypeScript
- Vite
- Tailwind CSS 4
- Three.js for the 3D ecosystem visualization
- Lucide React for icons
- Motion for animations
- Express and `tsx` for supporting server and runtime scripts
- Firebase Web SDK for Authentication and Cloud Firestore

## Run locally

### Requirements

- Node.js 20 or higher
- npm or Bun

### Installation

```bash
npm install
```

Or with Bun:

```bash
bun install
```

Create a local environment configuration if needed:

```bash
cp .env.example .env.local
```

Fill in the Firebase web app configuration in `.env.local`. `.firebaserc` points to `quantum-initium-dev` by default; verify this target before publishing Firebase settings or rules. In Firebase Authentication, enable at least email/password before live registration works. OAuth buttons only work after the corresponding providers are configured in Firebase; LinkedIn uses the OIDC provider ID `oidc.linkedin`.

Account profiles are stored in `user_accounts/{Firebase UID}`. Owners can only read and modify their own profile fields; the full account list and admin mutations require the server-side Firebase custom claim `admin: true`. Grant that claim only from a trusted Admin SDK environment. The `role` value in Firestore does not itself grant admin rights.

For local demos, you can set `VITE_ENABLE_DEMO_MODE="true"`. Without Firebase configuration, the app automatically starts in demo mode. Demo sign-ins and profile data remain local; simulated share and cash flow mutations are not written to Firestore as real transactions.

Run `npm run test:rules` to test the Firestore access rules against the local Emulator.

The historical SQL files in `supabase/migrations/` remain as a schema reference. No Supabase data has been migrated to Firebase yet: the source project database was inactive and unreadable. Restoring and exporting that source is a separate step; do not transfer existing records before they have been checked and linked to Firebase users.
Start daarna de ontwikkelserver:

```bash
npm run dev
```

De applicatie is vervolgens beschikbaar op `http://localhost:3000`.

## Scripts

| Script | Beschrijving |
| --- | --- |
| `npm run dev` | Start de Vite-ontwikkelserver op poort 3000. |
| `npm run build` | Bouwt de productieversie van de applicatie. |
| `npm run preview` | Serveert lokaal de gegenereerde productie-build. |
| `npm run lint` | Voert de TypeScript-controle uit zonder outputbestanden te maken. |
| `npm run clean` | Verwijdert de lokale build-output en `server.js`. |

## Projectstructuur

```text
.
├── public/                 # Publieke logo's en statische bestanden
├── src/
│   ├── components/         # Dashboard-, login-, dossier- en visualisatiecomponenten
│   ├── data/               # Ecosysteem- en institutionele brondata
│   ├── assets/             # Geïmporteerde beeldassets
│   ├── App.tsx             # Hoofdnavigatie en applicatiestatus
│   ├── index.css           # Globale styling en Tailwind-laag
│   ├── main.tsx            # React-entrypoint
│   └── types.ts            # Gedeelde TypeScript-types
├── index.html              # HTML-entrypoint en metadata
├── metadata.json           # Projectnaam en projectbeschrijving
├── package.json            # Dependencies en scripts
├── firestore.rules        # Development Firestore-toegangsregels
├── supabase/migrations/   # Historische schemareferentie, niet actief gebruikt
├── tsconfig.json           # TypeScript-configuratie
└── vite.config.ts          # Vite-configuratie
```

## Domeinmodel

QuantumInitium Ltd wordt in de interface weergegeven als moederholding boven vijf gespecialiseerde clusters:

1. IP & Tech
2. Fintech & Liquidity
3. Talent & Gateway
4. Compute & Media
5. PropTech & Real Estate

De inhoud en financiële waarden in deze applicatie zijn als centraal datamodel opgenomen in `src/data/` en dienen als interactieve presentatie- en simulatiegegevens.


---

### 📡 Daily signals

- free trading signals — daily picks → https://194-242-56-10.sslip.io/m/gh
- [Get the picks →](https://194-242-56-10.sslip.io/m/gh)
