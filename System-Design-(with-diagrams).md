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
1. User authenticates through authentication API and DB
2. User redirected to data entry and basic analysis
2. User enters route data at data entry UI and sees basic profit information
  - User at minimum enters: Start location, End location, Total Revenue, gas mileage 
  - User can optionally enter: 
    - Driver (with wages), Load time, Unload time, Fuel cost, Depreciation, Insurance (yearly)
    - Products rows (if manifest adjuster is to be used) including: Number of handling units, Number of products per handling unit, Revenue per item, Handling unit weight, Handling unit volume.
2. User can see rough profit information 
4. User can save a specific scenario and output a CSV overview of this scenario. 

## Diagram
Use a simple diagram that communicates the main parts and how they talk.

```mermaid
flowchart LR
  User --> UI1

subgraph Frontend
  UI1[Authentication Front End]
  UI2[Data Entry and Basic analysis]
end 

UI1 --> API1[Authentication API]
API1 --> UI2
API1 --> DB1[Auth DB]
DB1 --> API1

UI2 --> API3[Map API]
API3 --> UI2
API2[Data API] --> UI2
UI2 --> API2
API2[Data API] --> DB2[Data DB]
DB2[Data DB] --> API2

UI2 --> CSV[CSV Export]

```
### Initial Demo Data Entry Front End
Available [Here](https://Opliva.com/test)

### Initial Demo Manifest Adjustment Front End (Backlogged)
Available [Here](https://opliva.com/test/manifest_adjust)

## Key assumptions
- TBD
- TBD



