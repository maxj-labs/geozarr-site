---
description: GeoZarr V1 release roadmap — text freeze on 18 December 2026, SWG vote from 12 to 26 January 2027, then OGC Architecture Board review and public comment.
---

# V1 Roadmap

GeoZarr V1 is an OGC candidate standard that cites the `proj`, `spatial` and `multiscales` conventions at their v1.0 releases. The SWG approved the first V1 roadmap in February 2026 and agreed the dates below at its [19 November 2026 meeting](/minutes/2026-11-19).

| Convention | Repo |
|------------|------|
| **proj** (`proj:`) | [zarr-conventions/proj](https://github.com/zarr-conventions/proj) |
| **spatial** (`spatial:`) | [zarr-conventions/spatial](https://github.com/zarr-conventions/spatial) |
| **multiscales** | [zarr-conventions/multiscales](https://github.com/zarr-conventions/multiscales) |

## Timeline

| When | Milestone |
|------|-----------|
| 18 December 2026 | **Text freeze** for the V1 document and the three conventions |
| 18 December – 7 January | Comment period on the SWG list, Agora and GitHub |
| 7 January 2027 | SWG meeting: decide on comments raised during the freeze |
| 7 – 12 January | Comments resolved; v1.0 releases of the conventions tagged |
| 12 – 26 January | **SWG vote** to release the candidate standard for OGC review |
| From late January | OGC Architecture Board and Naming Authority review, then public comment (normally about 45 days) |
| April 2027 (target) | SWG responds to comments, followed by the OGC Technical Committee vote |

## Milestone 1: Text Freeze

**Target:** 18 December 2026

All content complete and ready for formal review. After the freeze only editorial corrections are made. Other comments are collected during the comment period and decided at the 7 January meeting.

**Exit Criteria:**

- V1 document on the OGC template, with requirements classes, conformance classes and an abstract test suite
- Fixes to the three conventions merged, with Semantic Versioning adopted from v1.0
- JSON Schemas stable and validated
- At least 3 implementations documented for each convention
- A decision on every open issue: resolved, or deferred to a later version

## Milestone 2: SWG Vote

**Target:** 12 – 26 January 2027

The SWG votes by email to release the candidate standard for review by the OGC Architecture Board and the Naming Authority, ahead of public comment. This is not the final adoption vote, which belongs to the OGC Technical Committee.

**Exit Criteria:**

- Comments from the freeze period resolved
- v1.0 releases of `proj`, `spatial` and `multiscales` tagged, and cited by the V1 document
- SWG vote passed

OGC members who wish to vote need to opt in to the SWG on [Agora](https://agora.ogc.org/c/discover-swgs/geozarr-swg) and ask for voting status; a 30-day waiting period applies. See [Get Involved](/get-involved).

## Milestone 3: OGC Review and Public Comment

**Target:** February – March 2027

OGC staff take the document to the Architecture Board and the Naming Authority, and it is released for public comment.

**Exit Criteria:**

- Architecture Board and Naming Authority review complete
- Public comment period completed

## Milestone 4: Adoption

**Target:** April 2027

**Exit Criteria:**

- Comments addressed by the SWG
- OGC Technical Committee vote passed
- Release artifacts published

## After V1

The conventions follow Semantic Versioning from v1.0, so data written for v1.0 stays valid through every 1.x release.

- **1.1:** support for other kinds of coordinates, explicit coordinates first
- **2.0:** proposals that would make v1.0 data invalid
- Linked datasets convention (multi-variable relationships, heterogeneous coordinates)

## Progress Tracking

<script setup>
import { data } from './roadmap.data.js'
</script>

<RoadmapTracker :milestones="data.milestones" />

View the full [GitHub Project Board](https://github.com/orgs/zarr-developers/projects/12) for details.
