# M1 — Requirements Sign-off · Bed Management & ADT

> **Hospital Operations Suite Mini-Project 2 · P2 (PRD-02) · S-tier (<50 beds)**
> Gate: **Sat 11 Jul 2026** · Status: **COMPLETE** ✅
> Team of 2 · Course sprint 11 → 16 July 2026

This document is the complete **M1 (Requirements sign-off)** package for the P2
Bed Management & ADT mini-project, per the course milestone schedule:
scoped requirement list, user-story shortlist (≤6), data-model draft (ERD),
compliance checklist, team roles — plus the P2-specific deliverable, the
**bed state machine, drawn**.

A Word version of this document is in this repo:
[`M1_Document.docx`](M1_Document.docx).

---

## 1. Scoped functional requirements (PRD-02 §6, Phase 1 at S-tier ●)

| FR | Requirement | S-tier |
|----|-------------|--------|
| FR-1 | Bed master: ward, room, bed, class (Gen / Semi / Private / ICU / HDU / Isolation), attributes (O2, monitor, negative pressure) | ● Mandatory |
| FR-2 | Live bed board with state machine: Vacant→Reserved→Occupied→Dirty→Cleaning→Ready; plus Blocked | ● Mandatory |
| FR-3 | Admission workflow with bed assignment; ADT^A01-style events emitted | ● Mandatory |
| FR-4 | Intra-hospital transfer (ADT^A02) with class-change and billing-effective timestamps | ● Mandatory |
| FR-5 | Discharge → housekeeping task auto-creation → ready confirmation | ◐ Recommended (committed — core of the demo) |
| FR-11 | Gender / infection-cohort constraints on shared rooms (warning on violation) | ● Mandatory |
| FR-14 | Bassinet / newborn bed linkage to mother's bed | ● Mandatory |

**Out of Phase-1 scope** (named as roadmap if asked): FR-6 payer entitlement
engine, FR-7 EDD, FR-8 reservations, FR-9 surge mode, FR-10 analytics,
FR-13 day-care pool, RTLS. **No GenAI features** (instructor direction):
milestones, FRs and NFRs only.

## 2. Non-functional requirements (committed subset, PRD-02 §7)

| NFR | Commitment |
|-----|------------|
| Real-time visibility | Bed-state change visible on all boards in **< 5 s** |
| Audit trail | Every state change logged: who / when / from-state / to-state (3-year retention design) |
| Interoperability | Event rows mirror HL7 v2 ADT^A01/A02/A03; data model maps to FHIR R4 `Location` / `Encounter` |
| Privacy (DPDP Act 2023) | Public bed board must not show full patient identity — de-identified initials + token display is the default |

## 3. User stories (≤6)

1. As a **bed manager**, I want one live board of every bed (vacant / reserved / occupied / dirty / cleaning / ready / blocked) so that assignment takes seconds, not phone calls. *(FR-2)*
2. As an **admission clerk**, I want to admit a patient by choosing from only assignable (Vacant/Ready) beds so admissions can't land on occupied or dirty beds. *(FR-1, FR-3)*
3. As a **clinician**, I want intra-hospital transfers to record the bed-class change with a billing-effective timestamp so billing disputes are avoided. *(FR-4)*
4. As a **housekeeping supervisor**, I want a cleaning task auto-created the moment a patient is discharged, and to mark the bed Cleaning then Ready, so turnaround needs no phone calls. *(FR-5)*
5. As a **nursing supervisor**, I want a warning (with override + mandatory reason) when an assignment mixes genders or infection cohorts in a shared room, so cohort policy violations are deliberate and auditable. *(FR-11)*
6. As a **maternity nurse**, I want a newborn's bassinet admission linked to the mother's admission so mother and baby are never separated on the board. *(FR-14)*

## 4. Team roles

| Member | Role | Owns |
|--------|------|------|
| Member 1 (repo owner) | Backend & data lead | Schema/DDL, state machine, ADT workflows (admit / transfer / discharge), seed data, pytest suite |
| Member 2 (Soham) | Frontend & delivery lead | Bed board UI + polling, housekeeping / admit / transfer screens, README / report, demo script, compliance checklist upkeep |

Both: code review of each other's work; viva preparation shared.

## 5. Compliance checklist (PRD-02 §8 → feature mapping)

| Instrument | Obligation | Where in our system |
|------------|------------|---------------------|
| Clinical Establishments Act 2010 | Registered bed count is a licence parameter; flag excess | `licensed_beds` config; board warns when configured beds > licensed |
| NABH 6th Ed (AAC, FMS) | Documented admission process, allocation criteria, safe transfer | Admit / transfer workflows with validation; bed-state audit log |
| DPDP Act 2023 | Public bed board must not display full patient identity | Privacy display mode (initials + token) default-on; named view is an explicit staff action |
| PMJAY / CGHS scheme rules | Ward-class entitlements | Phase-2 roadmap (FR-6) — bed classes already modelled so the rules engine can bolt on |
| Biomedical Waste Rules 2016 | Bed-count-linked BMW authorisation category | Design intent: bed-count config change should alert compliance officer |
| DM Act 2005 / state surge directives | Real-time bed reporting in emergencies | Phase-3 roadmap (FR-9 / FR-12) — event log + board API are the feed points |
| HL7 v2 ADT / FHIR R4 | Interop with billing, dashboards | ADT event rows (A01/A02/A03); beds ↔ FHIR `Location`, admissions ↔ `Encounter` |

## 6. Bed state machine — drawn (P2-specific M1 deliverable, FR-2)

```mermaid
stateDiagram-v2
    [*] --> Vacant
    Vacant --> Reserved : reserve bed
    Vacant --> Occupied : admit (A01)
    Vacant --> Blocked : maintenance
    Reserved --> Occupied : admit (A01)
    Reserved --> Vacant : cancel reservation
    Occupied --> Dirty : discharge (A03) / transfer-out (A02)
    Dirty --> Cleaning : housekeeping starts
    Cleaning --> Ready : housekeeping marks ready
    Ready --> Occupied : direct admit
    Ready --> Vacant : inspection confirmed
    Ready --> Blocked : maintenance
    Blocked --> Vacant : maintenance done
```

**Rules**

- Anything not drawn above is **illegal** and is rejected with an error (e.g. Occupied→Ready, Dirty→Occupied, Vacant→Ready).
- Patients can only be assigned into **Vacant** or **Ready** beds.
- **Occupied→Dirty** (discharge or transfer-out) always auto-creates a housekeeping task (FR-5) — the two are one transaction.
- Every transition is validated by a single pure function and written to the audit log (who / when / from-state / to-state).

## 7. Data-model draft (ERD)

```mermaid
erDiagram
    wards ||--|{ beds : contains
    beds ||--o{ admissions : "hosts"
    patients ||--o{ admissions : "has episodes"
    admissions |o--o{ admissions : "newborn links to mother (FR-14)"
    admissions ||--o{ transfers : "moved by"
    beds ||--o{ transfers : "from / to"
    beds ||--o{ housekeeping_tasks : "cleaned via"
    beds ||--o{ bed_state_log : "audited by"
    admissions ||--o{ adt_events : "emits A01/A02/A03"

    wards {
        int id PK
        text name
        text ward_type
    }
    beds {
        int id PK
        int ward_id FK
        text room
        text bed_no
        text bed_class "Gen/Semi/Private/ICU/HDU/Isolation"
        int has_o2
        int has_monitor
        int negative_pressure
        text state "Vacant..Blocked (FR-2)"
    }
    patients {
        int id PK
        text name "synthetic only"
        text gender "M/F"
        text dob
        text infection_flag "none/contact/droplet/airborne"
    }
    admissions {
        int id PK
        int patient_id FK
        int bed_id FK
        text admit_ts
        text discharge_ts
        text status "active/discharged"
        int mother_admission_id FK "FR-14"
        text override_reason "FR-11 cohort"
    }
    transfers {
        int id PK
        int admission_id FK
        int from_bed_id FK
        int to_bed_id FK
        text class_change
        text billing_effective_ts "FR-4"
    }
    housekeeping_tasks {
        int id PK
        int bed_id FK
        text status "Pending/Cleaning/Done (FR-5)"
        text created_ts
        text done_ts
    }
    bed_state_log {
        int id PK
        int bed_id FK
        text from_state
        text to_state
        text actor "audit NFR"
        text ts
    }
    adt_events {
        int id PK
        text event_type "A01/A02/A03"
        int admission_id FK
        text ts
        text detail
    }
```

Plus a two-column `config` key-value table (`licensed_beds`, `hospital_name`)
backing the Clinical Establishments Act licence check.

## 8. Ground rules

- **Synthetic patients only** — no real personal data anywhere (DPDP discipline).
- External systems (PMJAY, ABDM, …) are **mocked with stubs** — no real government APIs.
- Stack: Python 3.9+ / Flask / SQLite / Chart.js — offline-capable, deterministically seeded demo data.

---

*Implementation lives in the project repository (`bed-management-adt`); this repo is the standalone M1 requirements-sign-off artifact.*
