_Owner: TBD | Last updated: 2026-01-09 | Status: Draft_

# System Design (with diagrams)

> The big picture: main parts, how they talk, data flow, key assumptions, and links to important resources (Design Doc). Builds a shared mental model so teammates and reviewers can follow your design.

## Big picture
### Components
- Client/UI: Flask based web page used to interact with database
- API/service(s): APIs are all created and managed in python. 
- Data store(s): Data will be stored in one MySQL database. 
- External dependencies: Flask, mysql.connector, .env for key management, Decimal used for correcting floating point errors. 

### Data flow
1. User enters route data at data entry UI and sees basic profit information
  - User at minimum enters: Start location, End location, Total Revenue, gas mileage 
  - User can optionally enter: 
    - Driver (with wages), Load time, Unload time, Fuel cost, Depreciation, Insurance (yearly)
    - Products rows (if manifest adjuster is to be used) including: Number of handling units, Number of products per handling unit, Revenue per item, Handling unit weight, Handling unit volume.
2. User can see rough profit information 
3. IF user enters specific profit information User can adjust manifest in Manifest adjustment UI
4. User can save a specific scenario and output a CSV overview of this scenario. 

## Diagram
Use a simple diagram that communicates the main parts and how they talk.

```mermaid
flowchart LR
  User --> UI1

subgraph Frontend
  UI1[Data Entry UI]
  UI2[Manifest adjustment UI]
end 

UI1 --> API[Flask API]
UI2 --> API
UI1 --> UI2

API -->UI2
API --> DB[MySQL Database]
```
### Initial Demo Data Entry Front End
Available [Here](Opliva.com/test)

### Initial Demo Manifest Adjustment Front End
Available [Here](https://opliva.com/test/manifest_adjust)

## Key assumptions
- TBD
- TBD

## Notes for diagrams, images, and rich docs
- Prefer simple diagrams over dense architecture pictures; link to the full design doc if needed.
- If you include images, ensure they have alt text and are stable URLs.

