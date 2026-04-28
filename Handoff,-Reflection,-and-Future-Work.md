_Owner: TBD | Last updated: 2026-01-09 | Status: Draft_

# Handoff, Reflection, and Future Work

> Limits of the current build, “if we had two more weeks,” and tips for the next team. Shows thoughtful reflection and sets up continuity.

## Limits of the current build
- No optimization flow as originally required, this was backlogged by project sponsor.
- Currently distance is calculated each time and could be snapshotted in the database as well. 
- Create_route in access_db is currently recreating a temp header to pass to _calculate_vehicle_costs which then passes that header to get_trip_length this could be streamlined.
- Strengthen and standardize the data structures used to pass data between functions, blueprints, and procedures. Make standard data structures for each table and switch from passing arguments between functions to passing objects. 
- Current anon user flow creates its own database entry and could allow bots or users to store data on the database unrestricted. This should be depreciated after stakeholder testing

## If we had two more weeks
- Work on optimization flow and manifest adjustment flow.
- Sponsor will have notes for us next term. 

## Tips for the next team
- Start with: [Home](<Home>) and [Developer Setup & Project Conventions](<Developer Setup & Project Conventions>)
- Review: [Decision Log (short design notes)](<Decision Log (short design notes)>) and [Risk Register & Mitigations](<Risk Register & Mitigations>)
- Use: [Demo Scripts](<Demo Scripts>) as acceptance checks

