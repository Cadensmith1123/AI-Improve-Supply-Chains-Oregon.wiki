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

- **Date:** 2026-02-03
  - **Owner:** David Foster
  - **Question:** How should password resets be handled? 
  - **Options considered:** A)Use email to send a password reset link B)Use an authenticator app to identify a person and allow password reset C) Use recovery codes or rely on a database admin to do verification and reset
  - **Decision:** B
  - **Why:** option A would cause problems when migrating or handing off the project and option C is unreliable
  - **Consequences:** If a user loses their phone they are likely locked out. This also requires one new dependency and new data in the users table. 

- **Date:** 2026-04-21
  - **Owner:** David Foster
  - **Question:** For non logged in users (session users) should their authentication lapse and their data be cleared in a specified time frame or should the database only clear their data if they have been inactive for longer than 7 days. 
  - **Options considered:** A)Mint a JWT that lasts for 7 days at the end of that period they are locked out no matter when they were last active B) Maintain the account for 7 days after last active session. 
  - **Decision:** B
  - **Why:** Sponsor preference.
  - **Consequences:** Users may stay in session mode for too long increasing the amount of data they can lose if a cookie is deleted. This will require implementing a "last_active" column in the user database and minting a "recovery cookie" to facilitate the reminting of a JWT. 

- **Date:** 2026-04-28
  - **Owner:** David Foster
  - **Question:** If a user logs into a different account while they have an active anon recovery cookie what should happen? 
  - **Options considered:** A)Delete the anon recovery token  B)keep the anon recovery token
  - **Decision:** B
  - **Why:** We would like to err on the side of strange UI behavior over data loss.
  - **Consequences:** If a user logs into a different account while they have an active recovery token if a JWT is reissued for their session they will be redirected to the temp account associated with the recovery token not their logged in account. 