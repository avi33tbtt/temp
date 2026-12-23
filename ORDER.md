# Order of work

**Done: 19 of 113 tasks. Remaining: 94.** Updated 2026-12-23.

Phases are listed so that needs come first. The counts and ticks below are a copy of each repo's tracker;
if they differ, the repo's tracker is right.

| # | Repo | Phase | What | Needs | Done | Left |
|---|---|---|---|---|---|---|
| 1 | EMR | [E0](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E0.md) | Skeleton and form format | nothing | 4/4 | 0 |
| 2 | EMR | [E8](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E8.md) | Terminology | E0 | 5/5 | 0 |
| 3 | EMR | [E1](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E1.md) | Records | E0 | 6/6 | 0 |
| 4 | EMR | [E2](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E2.md) | Forms | E1 | 4/6 | 2 |
| 5 | VCEI | [P10](https://github.com/avi33tbtt/VibeRounds-Clinical-Extension-Infrastructure-VCEI/blob/main/tracker/P10.md) | EMR form export | E0 | 0/5 | 5 |
| 6 | EMR | [E3](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E3.md) | FHIR export | E1 | 0/4 | 4 |
| 7 | EMR | [E4](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E4.md) | Check in analytics apps | E3 | 0/4 | 4 |
| 8 | EMR | [E5](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E5.md) | Context and Marketplace | E2, P10 | 0/4 | 4 |
| 9 | EMR | [E6](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E6.md) | Patient API and assignment | E2 | 0/5 | 5 |
| 10 | EMR | [E7](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E7.md) | Demo release | E4, E5, E6 | 0/4 | 4 |
| 11 | EMR | [E9](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E9.md) | Front desk | E1 | 0/4 | 4 |
| 12 | EMR | [E10](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E10.md) | Consultation and prescribing | E2, E8 | 0/5 | 5 |
| 13 | EMR | [E11](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E11.md) | Orders and results | E10 | 0/5 | 5 |
| 14 | EMR | [E12](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E12.md) | Inpatient | E11 | 0/4 | 4 |
| 15 | EMR | [E13](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E13.md) | Billing and pharmacy | E11 | 0/4 | 4 |
| 16 | EMR | [E14](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E14.md) | Administration and reports | E12, E13 | 0/4 | 4 |
| 17 | EMR | [E15](https://github.com/avi33tbtt/Vibe-Rounds-Contextual-EMR/blob/main/tracker/E15.md) | Production hardening | E14 | 0/5 | 5 |
| 18 | PHR | [H0](https://github.com/avi33tbtt/Vibe-Rounds---PHR/blob/main/tracker/H0.md) | Skeleton | E6 | 0/4 | 4 |
| 19 | PHR | [H1](https://github.com/avi33tbtt/Vibe-Rounds---PHR/blob/main/tracker/H1.md) | Join and sign-in | H0 | 0/3 | 3 |
| 20 | PHR | [H2](https://github.com/avi33tbtt/Vibe-Rounds---PHR/blob/main/tracker/H2.md) | Tasks and entry | H1 | 0/4 | 4 |
| 21 | PHR | [H3](https://github.com/avi33tbtt/Vibe-Rounds---PHR/blob/main/tracker/H3.md) | History and export | H2 | 0/3 | 3 |
| 22 | PHR | [H4](https://github.com/avi33tbtt/Vibe-Rounds---PHR/blob/main/tracker/H4.md) | Real EMR and release | H3 | 0/3 | 3 |
| 23 | CIP | [C0](https://github.com/avi33tbtt/Vibe-Rounds---CIP/blob/main/tracker/C0.md) | Skeleton | E6 | 0/3 | 3 |
| 24 | CIP | [C1](https://github.com/avi33tbtt/Vibe-Rounds---CIP/blob/main/tracker/C1.md) | Identity and consent | C0 | 0/3 | 3 |
| 25 | CIP | [C2](https://github.com/avi33tbtt/Vibe-Rounds---CIP/blob/main/tracker/C2.md) | Entry | C1 | 0/4 | 4 |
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

### 4. EMR E2 (4/6)

- [x] E2.1 Import a form file with version and checksum
- [x] E2.2 Render fields, units, options, skip logic
- [x] E2.3 Save response and clinical records
- [x] E2.4 Rules and unit check
- [ ] E2.5 BMI calculation
- [ ] E2.6 Trend charts

### 5. VCEI P10 (0/5)

- [ ] P10.1 Copy the `vcei-form/1` schema into `schema/`
- [ ] P10.2 Export from the Studio draft: fields, contexts, audience, rules, skip logic, calculations
- [ ] P10.3 Report anything that cannot be carried over
- [ ] P10.4 Download button
- [ ] P10.5 Publish by pull request to Marketplace `emr/forms/<id>/` with `emr/manifest.json` and a checker

### 6. EMR E3 (0/4)

- [ ] E3.1 Map tables to FHIR R4 NDJSON and Bundle
- [ ] E3.2 De-identify
- [ ] E3.3 Choose patients and audit the export
- [ ] E3.4 Blood pressure rows

### 7. EMR E4 (0/4)

- [ ] E4.1 Import into Cohort app
- [ ] E4.2 Import into Case app
- [ ] E4.3 Import into Patterns
- [ ] E4.4 Re-import after an edit; record the behaviour

### 8. EMR E5 (0/4)

- [ ] E5.1 Match recorded codes to installed forms
- [ ] E5.2 Reuse recent values and merge duplicate fields
- [ ] E5.3 Sync Marketplace forms with checksums
- [ ] E5.4 Offer Marketplace forms from the cached index

### 9. EMR E6 (0/5)

- [ ] E6.1 One-time invite and patient sign-in
- [ ] E6.2 Doctor assigns, schedules and stops fields
- [ ] E6.3 Tasks, submit and history calls
- [ ] E6.4 Contract document and test fixtures
- [ ] E6.5 Doctor charts with patient-reported mark and flags

### 10. EMR E7 (0/4)

- [ ] E7.1 Synthetic demo data
- [ ] E7.2 Deploy and backup restore
- [ ] E7.3 Security and limits documents
- [ ] E7.4 End-to-end run

### 11. EMR E9 (0/4)

- [ ] E9.1 Registration, facility number, ID card print
- [ ] E9.2 Duplicate warning and merge with undo
- [ ] E9.3 Doctor schedules and appointments
- [ ] E9.4 Walk-in tokens and queue board

### 12. EMR E10 (0/5)

- [ ] E10.1 Visit screen: history, vitals, problems, plan
- [ ] E10.2 Templates, repeat last visit, sign and amend
- [ ] E10.3 Prescription with dose, route, frequency, duration
- [ ] E10.4 Allergy, duplicate and interaction checks
- [ ] E10.5 Attachments, referral and certificate printing

### 13. EMR E11 (0/5)

- [ ] E11.1 Test catalogue and order from the visit
- [ ] E11.2 Specimen collection and lab worklist
- [ ] E11.3 Result entry, verification, ranges, units
- [ ] E11.4 Critical result inbox
- [ ] E11.5 Imaging orders and reports

### 14. EMR E12 (0/4)

- [ ] E12.1 Wards, beds, admit, transfer
- [ ] E12.2 Nursing observations and fluid chart
- [ ] E12.3 Medicine orders and administration record
- [ ] E12.4 Discharge summary and checklist

### 15. EMR E13 (0/4)

- [ ] E13.1 Price list and charges from orders
- [ ] E13.2 Invoices, payments, refunds, day close
- [ ] E13.3 Insurance and claim export
- [ ] E13.4 Stock by batch and expiry, dispensing

### 16. EMR E14 (0/4)

- [ ] E14.1 Facility, departments, module switches
- [ ] E14.2 Role and permission editor, emergency access
- [ ] E14.3 Operational and public health reports
- [ ] E14.4 Import existing patients and full export

### 17. EMR E15 (0/5)

- [ ] E15.1 MFA, sessions, encryption in transit and at rest
- [ ] E15.2 Independent security test
- [ ] E15.3 Automatic backups and timed restore drill
- [ ] E15.4 Monitoring, error alerts, safe upgrades
- [ ] E15.5 Slow or lost network, load test, languages

### 18. PHR H0 (0/4)

- [ ] H0.1 API, web, lint, tests, CI
- [ ] H0.2 Copy `packages/core` from the EMR with checksums
- [ ] H0.3 Migrations with the shared clinical columns
- [ ] H0.4 Fake EMR patient API from the contract fixtures

### 19. PHR H1 (0/3)

- [ ] H1.1 Accept an invite and create the account
- [ ] H1.2 Sign-in, sessions, audit
- [ ] H1.3 Safety notice on screen

### 20. PHR H2 (0/4)

- [ ] H2.1 Pull assigned tasks and form versions
- [ ] H2.2 Entry screen with units and limits
- [ ] H2.3 Save locally, send from outbox
- [ ] H2.4 Show unsent and rejected values

### 21. PHR H3 (0/3)

- [ ] H3.1 Pull history from all channels
- [ ] H3.2 Simple trends
- [ ] H3.3 Download own data as FHIR

### 22. PHR H4 (0/3)

- [ ] H4.1 End to end with the EMR
- [ ] H4.2 Phone layout check
- [ ] H4.3 Deploy and limits document

### 23. CIP C0 (0/3)

- [ ] C0.1 Server, tests, CI
- [ ] C0.2 Local test chat
- [ ] C0.3 Fake EMR patient API

### 24. CIP C1 (0/3)

- [ ] C1.1 Link with a one-time code
- [ ] C1.2 Record consent and allow unlink
- [ ] C1.3 Audit without keeping message text

### 25. CIP C2 (0/4)

- [ ] C2.1 Ask for one assigned field
- [ ] C2.2 Parse number and unit
- [ ] C2.3 Confirm, then submit
- [ ] C2.4 Urgent-words reply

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
