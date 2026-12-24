# Order of work

**Done: 102 of 113 tasks. Remaining: 11.** Updated 2026-12-24.

Phases are listed so that needs come first. The counts and ticks below are a copy of each repo's tracker;
if they differ, the repo's tracker is right.

| # | Repo | Phase | What | Needs | Done | Left |
|---|---|---|---|---|---|---|
| 1 | EMR | [E0](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E0.md) | Skeleton and form format | nothing | 4/4 | 0 |
| 2 | EMR | [E8](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E8.md) | Terminology | E0 | 5/5 | 0 |
| 3 | EMR | [E1](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E1.md) | Records | E0 | 6/6 | 0 |
| 4 | EMR | [E2](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E2.md) | Forms | E1 | 6/6 | 0 |
| 5 | VCEI | [P10](https://github.com/avi33tbtt/VibeRounds-Clinical-Extension-Infrastructure-VCEI/blob/main/tracker/P10.md) | EMR form export | E0 | 5/5 | 0 |
| 6 | EMR | [E3](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E3.md) | FHIR export | E1 | 4/4 | 0 |
| 7 | EMR | [E4](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E4.md) | Check in analytics apps | E3 | 4/4 | 0 |
| 8 | EMR | [E5](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E5.md) | Context and Marketplace | E2, P10 | 4/4 | 0 |
| 9 | EMR | [E6](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E6.md) | Patient API and assignment | E2 | 5/5 | 0 |
| 10 | EMR | [E7](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E7.md) | Demo release | E4, E5, E6 | 4/4 | 0 |
| 11 | EMR | [E9](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E9.md) | Front desk | E1 | 4/4 | 0 |
| 12 | EMR | [E10](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E10.md) | Consultation and prescribing | E2, E8 | 5/5 | 0 |
| 13 | EMR | [E11](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E11.md) | Orders and results | E10 | 5/5 | 0 |
| 14 | EMR | [E12](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E12.md) | Inpatient | E11 | 4/4 | 0 |
| 15 | EMR | [E13](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E13.md) | Billing and pharmacy | E11 | 4/4 | 0 |
| 16 | EMR | [E14](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E14.md) | Administration and reports | E12, E13 | 4/4 | 0 |
| 17 | EMR | [E15](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E15.md) | Production hardening | E14 | 2/5 | 3 |
| 18 | PHR | [H0](https://github.com/avi33tbtt/Vibe-Rounds---PHR/blob/main/tracker/H0.md) | Skeleton | E6 | 4/4 | 0 |
| 19 | PHR | [H1](https://github.com/avi33tbtt/Vibe-Rounds---PHR/blob/main/tracker/H1.md) | Join and sign-in | H0 | 3/3 | 0 |
| 20 | PHR | [H2](https://github.com/avi33tbtt/Vibe-Rounds---PHR/blob/main/tracker/H2.md) | Tasks and entry | H1 | 4/4 | 0 |
| 21 | PHR | [H3](https://github.com/avi33tbtt/Vibe-Rounds---PHR/blob/main/tracker/H3.md) | History and export | H2 | 3/3 | 0 |
| 22 | PHR | [H4](https://github.com/avi33tbtt/Vibe-Rounds---PHR/blob/main/tracker/H4.md) | Real EMR and release | H3 | 3/3 | 0 |
| 23 | CIP | [C0](https://github.com/avi33tbtt/Vibe-Rounds---CIP/blob/main/tracker/C0.md) | Skeleton | E6 | 3/3 | 0 |
| 24 | CIP | [C1](https://github.com/avi33tbtt/Vibe-Rounds---CIP/blob/main/tracker/C1.md) | Identity and consent | C0 | 3/3 | 0 |
| 25 | CIP | [C2](https://github.com/avi33tbtt/Vibe-Rounds---CIP/blob/main/tracker/C2.md) | Entry | C1 | 4/4 | 0 |
| 26 | CIP | [C3](https://github.com/avi33tbtt/Vibe-Rounds---CIP/blob/main/tracker/C3.md) | One real channel | C2, H4 | 0/3 | 3 |
| 27 | EMR | [E16](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E16.md) | Go-live gates | E15, a facility | 0/5 | 5 |

## Tasks

### 1. EMR E0 (4/4)

- [x] E0.1 Repo layout, lint, test runner, CI
- [x] E0.2 API and web skeleton with health check
- [x] E0.3 `vcei-form/1` JSON schema and validator in `packages/core`
- [x] E0.4 Hand-made DM2 form and bad samples

### 2. EMR E8 (5/5)

- [x] E8.1 Concept tables and one search service
- [x] E8.2 Demo set with source mark
- [x] E8.3 Loaders ported from the Cohort app
- [x] E8.4 Terminology screen: files, jobs, releases, remove
- [x] E8.5 Optional test servers and codes from data

### 3. EMR E1 (6/6)

- [x] E1.1 Migrations for clinical tables
- [x] E1.2 Sign-in, roles, audit log
- [x] E1.3 Patients: add, search, open
- [x] E1.4 Encounters and diagnoses
- [x] E1.5 Observations, medicines, procedures, allergies, immunisations
- [x] E1.6 Correct and mark entered-in-error

### 4. EMR E2 (6/6)

- [x] E2.1 Import a form file with version and checksum
- [x] E2.2 Render fields, units, options, skip logic
- [x] E2.3 Save response and clinical records
- [x] E2.4 Rules and unit check
- [x] E2.5 BMI calculation
- [x] E2.6 Trend charts

### 5. VCEI P10 (5/5)

- [x] P10.1 Copy the `vcei-form/1` schema into `schema/`
- [x] P10.2 Export from the Studio draft: fields, contexts, audience, rules, skip logic, calculations
- [x] P10.3 Report anything that cannot be carried over
- [x] P10.4 Download button
- [x] P10.5 Publish by pull request to Marketplace `emr/forms/<id>/` with `emr/manifest.json` and a checker

### 6. EMR E3 (4/4)

- [x] E3.1 Map tables to FHIR R4 NDJSON and Bundle
- [x] E3.2 De-identify
- [x] E3.3 Choose patients and audit the export
- [x] E3.4 Blood pressure rows

### 7. EMR E4 (4/4)

- [x] E4.1 Import into Cohort app
- [x] E4.2 Import into Case app
- [x] E4.3 Import into Patterns
- [x] E4.4 Re-import after an edit; record the behaviour

### 8. EMR E5 (4/4)

- [x] E5.1 Match recorded codes to installed forms
- [x] E5.2 Reuse recent values and merge duplicate fields
- [x] E5.3 Sync Marketplace forms with checksums
- [x] E5.4 Offer Marketplace forms from the cached index

### 9. EMR E6 (5/5)

- [x] E6.1 One-time invite and patient sign-in
- [x] E6.2 Doctor assigns, schedules and stops fields
- [x] E6.3 Tasks, submit and history calls
- [x] E6.4 Contract document and test fixtures
- [x] E6.5 Doctor charts with patient-reported mark and flags

### 10. EMR E7 (4/4)

- [x] E7.1 Synthetic demo data
- [x] E7.2 Deploy and backup restore
- [x] E7.3 Security and limits documents
- [x] E7.4 End-to-end run

### 11. EMR E9 (4/4)

- [x] E9.1 Registration, facility number, ID card print
- [x] E9.2 Duplicate warning and merge with undo
- [x] E9.3 Doctor schedules and appointments
- [x] E9.4 Walk-in tokens and queue board

### 12. EMR E10 (5/5)

- [x] E10.1 Visit screen: history, vitals, problems, plan
- [x] E10.2 Templates, repeat last visit, sign and amend
- [x] E10.3 Prescription with dose, route, frequency, duration
- [x] E10.4 Allergy, duplicate and interaction checks
- [x] E10.5 Attachments, referral and certificate printing

### 13. EMR E11 (5/5)

- [x] E11.1 Test catalogue and order from the visit
- [x] E11.2 Specimen collection and lab worklist
- [x] E11.3 Result entry, verification, ranges, units
- [x] E11.4 Critical result inbox
- [x] E11.5 Imaging orders and reports

### 14. EMR E12 (4/4)

- [x] E12.1 Wards, beds, admit, transfer
- [x] E12.2 Nursing observations and fluid chart
- [x] E12.3 Medicine orders and administration record
- [x] E12.4 Discharge summary and checklist

### 15. EMR E13 (4/4)

- [x] E13.1 Price list and charges from orders
- [x] E13.2 Invoices, payments, refunds, day close
- [x] E13.3 Insurance and claim export
- [x] E13.4 Stock by batch and expiry, dispensing

### 16. EMR E14 (4/4)

- [x] E14.1 Facility, departments, module switches
- [x] E14.2 Role and permission editor, emergency access
- [x] E14.3 Operational and public health reports
- [x] E14.4 Import existing patients and full export

### 17. EMR E15 (2/5)

- [ ] E15.1 MFA, sessions, encryption in transit and at rest
- [ ] E15.2 Independent security test
- [x] E15.3 Automatic backups and timed restore drill
- [x] E15.4 Monitoring, error alerts, safe upgrades
- [ ] E15.5 Slow or lost network, load test, languages

### 18. PHR H0 (4/4)

- [x] H0.1 API, web, lint, tests, CI
- [x] H0.2 Copy `packages/core` from the EMR with checksums
- [x] H0.3 Migrations with the shared clinical columns
- [x] H0.4 Fake EMR patient API from the contract fixtures

### 19. PHR H1 (3/3)

- [x] H1.1 Accept an invite and create the account
- [x] H1.2 Sign-in, sessions, audit
- [x] H1.3 Safety notice on screen

### 20. PHR H2 (4/4)

- [x] H2.1 Pull assigned tasks and form versions
- [x] H2.2 Entry screen with units and limits
- [x] H2.3 Save locally, send from outbox
- [x] H2.4 Show unsent and rejected values

### 21. PHR H3 (3/3)

- [x] H3.1 Pull history from all channels
- [x] H3.2 Simple trends
- [x] H3.3 Download own data as FHIR

### 22. PHR H4 (3/3)

- [x] H4.1 End to end with the EMR
- [x] H4.2 Phone layout check
- [x] H4.3 Deploy and limits document

### 23. CIP C0 (3/3)

- [x] C0.1 Server, tests, CI
- [x] C0.2 Local test chat
- [x] C0.3 Fake EMR patient API

### 24. CIP C1 (3/3)

- [x] C1.1 Link with a one-time code
- [x] C1.2 Record consent and allow unlink
- [x] C1.3 Audit without keeping message text

### 25. CIP C2 (4/4)

- [x] C2.1 Ask for one assigned field
- [x] C2.2 Parse number and unit
- [x] C2.3 Confirm, then submit
- [x] C2.4 Urgent-words reply

### 26. CIP C3 (0/3)

- [ ] C3.1 Choose a channel; record its terms and privacy check
- [ ] C3.2 Adapter
- [ ] C3.3 End to end and limits document

### 27. EMR E16 (0/5)

- [ ] E16.1 Clinical safety review of rules and hazards
- [ ] E16.2 Legal and privacy check for the country
- [ ] E16.3 Real terminology and drug data loaded
- [ ] E16.4 Training, downtime procedure, support contact
- [ ] E16.5 Parallel pilot, then go or no-go
