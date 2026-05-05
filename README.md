# The Roundtable Mission

Official website for **The Roundtable Mission** — a licensed group home for boys ages 13–17 in Newark, NJ. Built with Next.js 14, Tailwind CSS, and Framer Motion. 501(c)(3) pending.

---

## About the Organization

The Roundtable Mission provides a structured, trauma-informed residential environment for adolescent boys who have been displaced from their families through the child welfare system. Located in Newark, New Jersey, the organization operates under a state-issued group home license and delivers a continuum of care that begins with residential stabilization and extends through successful community reintegration.

The name draws on the principle that every young man at the table has equal voice and equal worth — no hierarchy, no throwaway youth.

---

## Programs

### 1. Residential Group Home Program
The core program serves boys ages 13–17 who have been placed by the New Jersey Division of Child Protection and Permanency (DCPP) or referred through the courts. Residents live in a structured home environment with 24/7 staffing, individual treatment plans, and access to:

- Licensed clinical case management
- Educational advocacy and school enrollment support
- Life skills training (budgeting, cooking, job readiness)
- Mental health services and trauma-informed counseling
- Recreational programming and mentorship

Capacity: up to 6 residents at a time, with individualized placement goals targeting family reunification, kinship placement, adoption, or independent living.

### 2. Transitional Support & Aftercare Program
Boys who age out of or complete the residential program are supported through a structured aftercare pathway designed to prevent recidivism and homelessness. This program includes:

- Housing navigation and subsidized transitional housing referrals
- Continued life skills coaching and financial literacy
- Employment placement partnerships with Newark-area employers
- Ongoing mentorship from program alumni and community leaders
- Crisis intervention and re-entry support as needed

---

## Continuum of Care

```
Referral / Court Placement
        │
        ▼
  Intake & Assessment
  (screening, trauma history, educational status)
        │
        ▼
Residential Group Home
  (stabilization, treatment planning, daily structure)
        │
        ▼
Transitional Planning
  (90-day discharge prep: housing, education, employment)
        │
        ▼
  Aftercare Support
  (community reintegration, alumni network, crisis line)
```

Every resident moves through the continuum at their own pace. Discharge is never rushed; stability is the benchmark.

---

## Website Pages

The site is structured as seven public-facing pages:

| Route | Page | Purpose |
|---|---|---|
| `/` | **Home** | Mission statement, program overview, impact stats, call-to-action |
| `/about` | **About** | Organizational story, leadership team, licensing & compliance |
| `/programs` | **Programs** | Detailed breakdown of both programs and the continuum of care |
| `/admissions` | **Admissions** | Referral process, eligibility criteria, intake contact form |
| `/get-involved` | **Get Involved** | Volunteer, donate, and partnership opportunities |
| `/news` | **News & Updates** | Organization announcements, milestones, and press |
| `/contact` | **Contact** | General inquiry form, physical address, and staff directory |

---

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | [Next.js 14](https://nextjs.org/) (App Router) |
| Styling | [Tailwind CSS](https://tailwindcss.com/) |
| Animations | [Framer Motion](https://www.framer.com/motion/) |
| Language | TypeScript |
| Deployment | Vercel |
| Forms | React Hook Form |
| CMS / Content | MDX / static content (no CMS at this time) |

---

## Current Status

| Item | Status |
|---|---|
| 501(c)(3) application | Pending with IRS |
| NJ group home license | Active |
| Website | In development |
| Residential program | Operational |
| Aftercare program | In development |
| Fundraising page | Planned |

---

## Getting Started

### Prerequisites

- Node.js 18.17 or later
- npm, yarn, or pnpm

### Installation

```bash
git clone https://github.com/kstylez973/the-roundtable-mission-.git
cd the-roundtable-mission-
npm install
```

### Development

```bash
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Build

```bash
npm run build
npm start
```

### Lint

```bash
npm run lint
```

---

## Project Structure

```
the-roundtable-mission-/
├── app/
│   ├── layout.tsx          # Root layout, metadata, fonts
│   ├── page.tsx            # Home page
│   ├── about/
│   ├── programs/
│   ├── admissions/
│   ├── get-involved/
│   ├── news/
│   └── contact/
├── components/             # Shared UI components
├── public/                 # Static assets
├── styles/
│   └── globals.css
├── tailwind.config.ts
├── next.config.ts
└── tsconfig.json
```

---

## Contributing

This is an active nonprofit build. If you are a developer, designer, or content strategist who wants to contribute, open an issue or reach out through the contact page on the live site.

Please read through open issues before submitting new ones. Bug reports should include browser, OS, and steps to reproduce.

---

## License

MIT — see [LICENSE](./LICENSE) for details.

The Roundtable Mission name, logo, and program materials are the property of The Roundtable Mission organization and are not covered by the MIT license.

---

## Contact

For program inquiries, referrals, or partnerships, visit the contact page on the live site or email the organization directly through the intake form.

For code-related issues, open a GitHub issue in this repository.
