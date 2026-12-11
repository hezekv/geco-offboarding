<div align="center">

# HR Workforce

**GECO Asia · HR Business Partner Portal for Southeast Asia Operations**

A full-stack workforce lifecycle platform — configurable onboarding/offboarding checklists, consultant self-service portal, asset & access tracking with rule-based automation, time & leave approvals, and operational analytics.

[![Vue 3](https://img.shields.io/badge/Vue-3-4FC08D?logo=vuedotjs&logoColor=white)](https://vuejs.org/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-CSS-38BDF8?logo=tailwindcss&logoColor=white)](https://tailwindcss.com/)
[![Supabase](https://img.shields.io/badge/Supabase-Postgres%20%2B%20Storage-3ECF8E?logo=supabase&logoColor=white)](https://supabase.com/)
[![Vite](https://img.shields.io/badge/Vite-5-646CFF?logo=vite&logoColor=white)](https://vitejs.dev/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

[Live Demo](https://hr.geco.asia) · [Design System](https://hr.geco.asia/styleguide) · [Portfolio](https://hvaldez.netlify.app)

</div>

---

## Overview

HR Workforce replaces spreadsheet-driven HR operations with a single source of truth for the consultant lifecycle. HR Business Partners configure reusable checklist templates, launch per-consultant records, track assets and system access, and approve timesheets — while consultants complete their own checklists, upload documents, and submit timesheets from a dedicated self-service portal.

The product ships as **four surfaces** sharing one auth store, design system, and Supabase backend:

| Surface | Route | Audience |
|---|---|---|
| Marketing site | `/landing` | Public |
| HR admin workspace | `/dashboard` + sidebar modules | HR Business Partners |
| Consultant portal | `/portal/*` | Consultants (self-service) |
| Design system docs | `/styleguide` | Design & engineering |

## Demo Access

> Seeded demo environment — sample data only. The login page includes a click-to-autofill demo panel.

| Role | Email | Password |
|---|---|---|
| HR Admin | `tricia.almodiente@geco.asia` | `Geco@2026` |
| HR Admin | `mika.santos@geco.asia` | `Geco@2026` |
| Consultant | `kyay.mon@geco.asia` | `Geco@2026` |
| Consultant | `daniel.ong@geco.asia` | `Geco@2026` |

Sign-in routes by role: **HR → `/dashboard`**, **Consultant → `/portal`**.


## Features

### HR Admin
- **Consultant roster & profiles** — lifecycle statuses (`prospect → active ⇄ on_bench`, lifecycle-driven `offboarding → offboarded`), document vault with expiry tracking, engagement metrics, tabbed record history.
- **Configurable checklists** — requirement templates with nested sub-requirements, instructions, resource links, and multi-file attachments; active/inactive toggles, inline editing, and a **3-second undo** on destructive actions.
- **Offboarding & onboarding records** — one active record per consultant per flow, snapshot-on-create, status-gated actions, progress analytics, and hover-reveal record lists.
- **Assets & access** — asset catalog with auto-generated tags (`GECO-LT-1042`), assignment/return flows, system account registration with revoke/reactivate, and a live **automation panel**.
- **Time & leave** — approve, reject-with-reason, and revert-approved flows for timesheets and leave requests; combined **CSV export** of the filtered set.
- **Dashboard** — analytics widgets (upcoming last working days, cycle time, assets pending return, expiring documents) plus an **Action Center** that deep-links to the exact records needing attention.
- **Activity feed** — header notification bell built from the audit log, excluding your own actions.

### Consultant Portal
- Personal onboarding/offboarding checklists with progress tracking and task completion.
- File uploads split into *Resources from HR* vs *My uploads* (storage-path ownership convention).
- Timesheet submission with rejection-reason visibility.
- Completing the final task **finalizes the record and flips the consultant's lifecycle status** automatically.

### Cross-cutting
- Full **audit trail** (`entity.verb` actions with contextual metadata) on every mutation.
- **Exit-criteria validator** blocks archiving an offboarding while unapproved timesheets end before the last working day.
- WCAG 2.1 AA-oriented: keyboard operability, ARIA semantics, focus management, `prefers-reduced-motion` support.

## Architecture

### Template → Snapshot → Lifecycle

Configuration templates never mutate live records. Creating a record **snapshots** every active template (requirements → sub-requirements → files, with source-file lineage) into dedicated record tables. The consultant portal is the lifecycle engine:

```mermaid
flowchart LR
  A["Configuration templates<br/>(config_*)"] -->|snapshot on create| B["Live record<br/>(offboarding_* / onboarding_*)"]
  B -->|HR sends| C["Consultant portal"]
  C -->|first task completed| D["in_progress"]
  C -->|all active tasks completed| E["completed"]
  E --> F["Consultant status flips<br/>offboarded / active"]
```

```mermaid
stateDiagram-v2
  [*] --> draft
  draft --> sent: HR · Send to consultant
  sent --> in_progress: Portal · first task completed
  in_progress --> completed: Portal · all active tasks completed
  sent --> archived: HR · Archive (validator passes)
  in_progress --> archived: HR · Archive (validator passes)
  draft --> [*]: HR · Delete
  note right of completed: Locked · read-only
```

### Rule-based automation (`auto_source`)

Tasks can be tagged with automation rules in the offboarding templates. Rules ride the snapshot into live records and auto-complete when their condition is met:

| Rule | Condition |
|---|---|
| `assets:returned_all` | Every assigned asset returned |
| `accounts:revoked_all` | Every system account revoked |
| `NULL` | Manual completion |

Returning an asset or revoking an account triggers `evaluateAutoSources()`, which completes satisfied tasks, surfaces a feedback toast, and writes audit entries.

### Key engineering decisions
- **Snapshot immutability** — template edits never alter in-flight records.
- **Storage-prefix ownership** — one private bucket (`config-files`); path prefixes (`config-files/`, `offboarding/`, `onboarding/`, `consultants/`) distinguish HR vs consultant uploads. Files open via 60-second signed URLs.
- **Undo with deferred GC** — deletes remove DB rows immediately but defer storage cleanup until the 3s undo window closes; undo restores original IDs.
- **Audit-first mutations** — every write logs via `logActivity()`; the notification bell reads the same log.
- **Two-step actor resolution** — notifications fetch logs then profiles separately, avoiding PostgREST schema-cache join issues.

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | Vue 3 (`<script setup>` + Composition API) |
| Language | TypeScript |
| Styling | Tailwind CSS with custom design tokens |
| State | Pinia |
| Routing | Vue Router (role-gated) |
| Backend | Supabase — Postgres, Storage, Auth |
| Icons | lucide-vue-next + custom SVG-sprite `AppIcon` |
| Typography | IBM Plex Sans |
| Build | Vite |

## Design System

A living design system is documented in-app at **`/styleguide`** — foundations (color, type, spacing, iconography, elevation, motion), 12 component sections with interactive demos, product patterns (Action Center, exit-criteria validator, CSV export), and resources (accessibility, data conventions, contribution guide).

| Token | Value | Usage |
|---|---|---|
| Brand Teal | `#12607A` | Primary actions, links, active states |
| Deep Navy | `#122033` | Headings, dark surfaces |
| Ink | `#16202e` | Body text |
| Muted Slate | `#8A9BB0` | Metadata, placeholders |
| Success | `#177245` | Completed, approved |
| Warning | `#B0761A` | Pending, submitted |
| Danger | `#C24152` | Errors, rejected, destructive |
| Info | `#0284c7` | Informational |

Radii: `10px` (controls) · `xl` (cards) · `24px` (tables/modals) · `full` (pills/avatars). Motion: 150–200ms, reduced-motion aware.

## Data Model

| Domain | Tables |
|---|---|
| People | `profiles`, `consultants`, `consultant_documents` |
| Templates | `config_requirements`, `config_sub_requirements`, `config_files` |
| Offboarding | `offboardings`, `offboarding_requirements`, `offboarding_sub_requirements`, `offboarding_files` |
| Onboarding | `onboardings`, `onboarding_requirements`, `onboarding_sub_requirements`, `onboarding_files` |
| Assets & access | `assets`, `system_accounts` |
| Time & leave | `timesheets`, `leave_requests` |
| Audit | `activity_logs` |

**Conventions:** record refs `OB-YYMM{seq}` / `ON-YYMM{seq}` · asset tags `GECO-{LT|MN|PH|AC|PR|OT}-{4-digit}` · paired actor stamps (`completed_at/by`, `sent_at/by`, `revoked_at/by`, `approved_at/by`) · `consultants.user_id` links an auth user to their portal profile.

## Project Structure

```
src/
├── components/
│   ├── layout/          # AppLayout, AppSidebar, AppHeader, ConsultantLayout, NotificationBell
│   ├── config/          # RequirementModal (template editor, kind-aware)
│   ├── consultants/     # ConsultantModal
│   ├── offboarding/     # NewOffboardingModal, OffboardingRequirementModal
│   ├── onboarding/      # NewOnboardingModal, OnboardingRequirementModal
│   ├── AppIcon.vue      # SVG-sprite icon primitive
│   ├── StatusBadge.vue  # Lifecycle/task pills
│   ├── MetricCard.vue
│   └── InfoField.vue
├── views/
│   ├── Landing.vue  Login.vue  Dashboard.vue
│   ├── ConsultantList.vue  ConsultantDetail.vue
│   ├── ConfigList.vue  OnboardingConfigList.vue
│   ├── OffboardingList.vue  OffboardingProfile.vue
│   ├── OnboardingList.vue  OnboardingProfile.vue
│   ├── AssetsAccess.vue  TimeLeave.vue
│   ├── ConsultantChecklist.vue  ConsultantOnboarding.vue  ConsultantTimesheets.vue
│   └── StyleguideLayout.vue  StyleguideDocs.vue  Placeholder.vue
├── lib/
│   ├── supabase.ts      # Client
│   ├── utils.ts         # cn, formatDate, formatFileSize, fileKind
│   ├── activity.ts      # logActivity audit helper
│   ├── autoSource.ts    # evaluateAutoSources, isRuleSatisfied
│   ├── documents.ts     # Doc types, expiry states, consultant pills
│   ├── validators.ts    # hasUnapprovedTimesheets (exit criteria)
│   ├── csvExport.ts     # exportToCSV
│   └── domain-types.ts  # Regeneration-proof status unions
├── stores/auth.ts       # Session, role, consultantId
├── router/index.ts      # Role-gated routes
└── assets/              # Tailwind + design tokens
```

## Getting Started

### Prerequisites
- Node.js 18+
- A [Supabase](https://supabase.com) project

### Installation

```bash
git clone https://github.com/<your-username>/hr-workforce.git
cd hr-workforce
npm install
```

### Environment

Create `.env.local`:

```env
VITE_SUPABASE_URL=https://<project-ref>.supabase.co
VITE_SUPABASE_ANON_KEY=<your-anon-key>
```

> Use the **anon key** only — never commit a service-role key. Enforce access with Row Level Security.

### Supabase setup
1. Create the tables listed in [Data Model](#data-model) (or apply your SQL migrations).
2. Create a **private** Storage bucket named `config-files` with authenticated upload/read policies.
3. Seed `profiles` for HR users and link consultant accounts via `consultants.user_id`.
4. Enable RLS policies appropriate to your deployment.

### Run

```bash
npm run dev       # local development
npm run build     # production build
npm run preview   # preview the build
```

## Routes

| Path | Surface | Description |
|---|---|---|
| `/landing` | Public | Marketing page |
| `/login` | Public | Role-gated sign-in |
| `/dashboard` | HR | Analytics + Action Center |
| `/consultants`, `/consultants/:id` | HR | Roster & profile |
| `/offboarding-config`, `/onboarding-config` | HR | Checklist templates |
| `/offboarding-employees`, `/offboarding-employees/:id` | HR | Offboarding records |
| `/onboarding-records`, `/onboarding-records/:id` | HR | Onboarding records |
| `/assets-access` | HR | Assets & system accounts |
| `/time-leave` | HR | Approvals + CSV export |
| `/portal/checklist` | Consultant | My offboarding |
| `/portal/onboarding` | Consultant | My onboarding |
| `/portal/timesheets` | Consultant | My timesheets |
| `/styleguide` | Docs | Design system |

## Security Notes

- Demo credentials above are **seeded demo accounts** for the public demo environment. Remove the demo panel and seeded users before any real deployment.
- All file access uses short-lived (60s) signed URLs from a private bucket.
- Access control should be enforced server-side via Supabase RLS — the client is not a trust boundary.

## Roadmap

- [ ] Persisted notification read state (`read_at` / last-seen marker)
- [ ] HR-side timesheet & leave creation UI
- [ ] Regenerated Supabase types (remove `as any` casts)
- [ ] Consolidate mirrored offboarding/onboarding components behind a shared `kind` prop
- [ ] Server-side pagination for large datasets
- [ ] Automated testing (Vitest + Playwright)

## Author

**Hezekiah Nillaga Valdez** — UX/UI Designer & Front-end Developer
Portfolio: [hvaldez.netlify.app](https://hvaldez.netlify.app)

Designed and built end-to-end: information architecture, design system, UI engineering, and Supabase data layer.

## License

Released under the [MIT License](LICENSE).