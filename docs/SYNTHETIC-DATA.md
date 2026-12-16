<!-- @mine — created 2026-12-16. Reference list of the sample project records added to the live
     database at the owner's request, so they can always be identified and removed. -->

# Sample project records in the live database

These records were added on **2026-12-16** so the system holds a realistic history of local road
projects. They are written exactly as the *Project Management → Add Local Road* form writes them
(a `roads` row + a `projects` row + an activity-log entry), so they behave like any other record.

- **Realistic, but not real projects.** Names, contractors, barangays, amounts and dates are
  plausible for Mabini, Batangas and follow the office's own conventions (project IDs `MCEO-YYYY-NNN`,
  road network IDs `MBN-YYYY-NNN`, stationing `Sta. 0+000 to Sta. 0+XXX`).
- **English only**, per the owner's instruction — no Tagalog in names or descriptions.
- **Entered by:** `mae ortega`. **Validated by:** `jeicel ortega` on the approved ones.

## The records

| Year | Project | Barangay | Contractor | Appropriation | Status | Validation |
|---|---|---|---|---|---|---|
| 2016 | Concrete Paving of Poblacion Municipal Road | Poblacion | Pioneer Infrastructure Group | ₱1,520,000 | Turned over | Approved |
| 2017 | Reconstruction of Talaga Proper Farm-to-Market Road | Talaga Proper | Summit Ridge Construction | ₱2,380,000 | Turned over | Approved |
| 2018 | Drainage Improvement along San Teodoro Access Road | San Teodoro | Anchor Point Contractors | ₱1,800,000 | Turned over | Approved |
| 2019 | Asphalt Overlay of Mainit to Saguing Provincial Road | Mainit | Brightline Builders Corp. | ₱3,560,000 | Turned over | Approved |
| 2020 | Road Opening and Concreting of Ligaya to Pulong Anahao Road | Ligaya | Kalayaan Aggregates and Construction | ₱2,980,000 | Turned over | Approved |
| 2021 | Concrete Widening of Anilao East Coastal Road | Anilao East | Keystone Civil Works Inc. | ₱2,720,000 | Turned over | Approved |
| 2022 | Slope Protection along Gasang to Laurel Road | Gasang | Dalisay Engineering Services | ₱1,980,000 | Turned over | Approved |
| 2023 | Rehabilitation of San Jose to Santa Mesa Road | San Jose | Villareal Builders and Supply | ₱2,240,000 | Turned over | Approved |
| 2024 | Road Concreting of Pulong Niogan to Pulong Balibaguhan Road | Pulong Niogan | Marikit Paving and Construction | ₱3,200,000 | Turned over | Approved |
| 2024 | Installation of Solar Street Lights along Anilao Proper Diversion Road | Anilao Proper | Liwanag Electrical and Construction | ₱1,300,000 | Turned over | Approved |
| 2025 | Rehabilitation of Santo Tomas to Santo Nino Road | Santo Niño | Tanglaw Construction and Supply | ₱2,860,000 | Turned over | Approved |
| 2025 | Concrete Reblocking of Pilahan Road Section | Pilahan | Granite Peak Engineering & Construction | ₱1,700,000 | Turned over | Pending |
| 2026 | Concrete Road Reblocking at Barangay Anilao Proper, Mabini, Batangas | Anilao Proper | Marikit Paving and Construction | ₱650,000 | On track (35 %) | Pending |

## Record ids (for lookup or removal)

| Year | Project id | Road network id |
|---|---|---|
| 2016 | `4a32b8a3-5e62-4194-91a1-6898bccd9e93` | MBN-2016-001 |
| 2017 | `6a1c2271-5d76-44c0-a79c-5f1044a4d948` | MBN-2017-002 |
| 2018 | `e8f629bd-ace0-46bc-9c68-7c8347e45712` | MBN-2018-003 |
| 2019 | `4f9fbff9-3103-4051-b1a2-4b5fbeeb3dd4` | MBN-2019-004 |
| 2020 | `e98ca833-a135-4b12-bbf2-394bd4477afe` | MBN-2020-005 |
| 2021 | `9b1080d1-fbe8-4f44-bb14-7d5caf6fe2e0` | MBN-2021-006 |
| 2022 | `4bdf27fb-f7f8-4259-a3c3-0965d1381b7e` | MBN-2022-007 |
| 2023 | `4ce2f852-bad6-4281-983d-00b28cd6dd4e` | MBN-2023-008 |
| 2024 | `afa8911e-c43c-48c7-86a7-9c2fdb7c22b6` | MBN-2024-009 |
| 2024 | `9d5d36aa-972c-4933-9b72-56e2f2abb3c3` | MBN-2024-010 |
| 2025 | `1f6324dd-b1b2-4b3a-913e-432b692c5d41` | MBN-2025-011 |
| 2025 | `11776e64-33b9-4803-9d6b-d39908a9a172` | MBN-2025-012 |
| 2026 | `2ab04b02-38d7-4a05-91e8-201705a42078` | MBN-AR-2026-014 |

## What was changed outside the records themselves

- `project_locations` → one coverage line per record (`position = 1`, e.g.
  *"Barangay Poblacion, Mabini, Batangas"*), so the **Location** field of the Add/Edit Project form
  opens filled instead of blank. Records keep their `barangay_id` as well.
- `contractors` → the contractors these records use had empty **contact** and **PCAB licence**
  fields, which open blank in the Contractor Info tab and block a later edit (both are required).
  Filled for the eleven of them, e.g. Pioneer Infrastructure Group `0917-301-4412` /
  `PCAB-ALT-2026-01017`, Marikit Paving and Construction `0917-846-2210` / `PCAB-ALT-2026-01142`.
  Names, addresses and every other master record were left untouched.
- **Nothing was deleted or renamed.**

## Removing them

```sql
-- run only with the owner's explicit approval
delete from public.projects where id in (
  '4a32b8a3-5e62-4194-91a1-6898bccd9e93','6a1c2271-5d76-44c0-a79c-5f1044a4d948',
  'e8f629bd-ace0-46bc-9c68-7c8347e45712','4f9fbff9-3103-4051-b1a2-4b5fbeeb3dd4',
  'e98ca833-a135-4b12-bbf2-394bd4477afe','9b1080d1-fbe8-4f44-bb14-7d5caf6fe2e0',
  '4bdf27fb-f7f8-4259-a3c3-0965d1381b7e','4ce2f852-bad6-4281-983d-00b28cd6dd4e',
  'afa8911e-c43c-48c7-86a7-9c2fdb7c22b6','9d5d36aa-972c-4933-9b72-56e2f2abb3c3',
  '1f6324dd-b1b2-4b3a-913e-432b692c5d41','11776e64-33b9-4803-9d6b-d39908a9a172',
  '2ab04b02-38d7-4a05-91e8-201705a42078');
-- then remove the orphaned roads by road_network_id if desired
```
