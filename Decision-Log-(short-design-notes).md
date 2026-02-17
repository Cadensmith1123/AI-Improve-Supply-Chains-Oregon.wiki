_Owner: TBD | Last updated: 2026-01-09 | Status: Draft_

# Decision Log (short design notes)

> Small entries with: the question, options, the choice, and why (date + owner). Prevents re-hashing old debates and shows your reasoning to graders.

## Decision entries
Use short entries so decisions are easy to audit and do not require re-hashing.

### Template
- **Date:** YYYY-MM-DD
- **Owner:** @name
- **Question:** TBD
- **Options considered:** A) TBD, B) TBD, C) TBD
- **Decision:** TBD
- **Why:** TBD
- **Consequences:** TBD

### Entries
- **Date:** 2026-02-03
  - **Owner:** David Foster
  - **Question:** Should Supply and Demand tables and profit share logic be ignored? 
  - **Options considered:** A)Yes: More simple design to start, B) No: Front end logic will be ready for profit share and optimization later
  - **Decision:** A) Yes
  - **Why:** Project has been moving slow so keep it simple to begin with and move onto more complex logic later
  - **Consequences:** Supply and demand logic will need to be added when further along in the project. This will require editing procs and functions. 

- **Date:** 2026-02-03
  - **Owner:** Jim Cupples
  - **Question:** Should we focus on manifest adjustment or multi tenancy next
  - **Options considered:** A) manifest adjustment B) multi tenancy
  - **Decision:** B
  - **Why:** Multi tenancy will allow us to get a practical MVP done before working on extra features
  - **Consequences:** manifest adjustment may not be done this term

- **Date:** 2026-2-13
  - **Owner:** David Foster
  - **Question:** How should tenancy be handled
  - **Options considered:** A) Single database with tennant_id, B) Multi-database C) Single database with tennant_id and external auth
  - **Decision:** C
  - **Why:** Single database is easier to manage and migrate with many users with a small amount of data each, external auth allows us to maintain separation between PII and logical data better securing data. 
  - **Consequences:** Major refactor of code base, SCHEMA, functions, procedures. However DB test suite should easily find any errors. 
