_Owner: TBD | Last updated: 2026-01-09 | Status: Draft_

# Release Plan & Notes (milestones/demos)

> For each milestone: what’s new, how to try it, and known issues. Helps you plan demos, communicate change, and track progress over the term.

## Milestones
### Milestone 1 — TBD (Target: 2026-03-03)
Alpha Up and Ready
- Working alpha so we can collect feedback from project sponsors and mentors.

**How to try it**
1. Go to the URL: https://food.opliva.com/login


**Known issues**
- None

### Milestone 2 — TBD (waiting on sponsor input) (Target: 2026-04-28)
**What’s new**
- Users can try the application before creating an account and later upgrade to persistent account
- Users can update their password with an authenticator application
**How to try it**
1. [visit web app](food.opliva.com)
2. Click: try without an account 
3. Click: the banner link to upgrade account (pending)
4. Enter user info (username, password, email)
5. Setup authenticator app for password recovery
6. Logout
7. Click: Forgot Password?
8. Enter username and authenticator code
9. Enter new password
10. Login with new password 

**Known issues**
- If user logs into different account with active recovery cookie, then stays logged in more than 1 hour (JWT expiration time) JWT will be issued for the temp account instead of the logged in account. No data loss but could be awkward for the user.

## Demo readiness checklist (per milestone)
- [X] Tests passing
- [X] Demo script updated: [Demo Scripts](<Demo Scripts>)
- [X] Release notes updated: [Release Notes / Changelog](<Release Notes - Changelog>)

