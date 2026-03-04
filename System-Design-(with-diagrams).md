_Owner: David Foster| Last updated: 2026-03-04 | Status: Draft_

# System Design: Logistics & Financial Modeling Platform

## 1. Big Picture
This system is a multi-tenant logistics and financial modeling platform designed for the Oregon Department of Agriculture. It enables food hubs and farms to model the profitability of delivery routes by accounting for complex variables like fuel, labor, and product margins.

The platform separates the **physical definition** of a route (stops, vehicles, drivers) from the **financial scenario** (costs, revenue, snapshots), allowing users to perform "what-if" analysis on their supply chains without altering master data.

---

## 2. Architecture Overview
The application follows a **Layered Architecture** using Python/Flask. It strictly enforces **Multi-tenancy** at the application code level before queries reach the database.

### High-Level Layers
* **Presentation Layer (Flask Blueprints)**: Handles HTTP requests, HTML rendering (Jinja2), and API responses.
* **Business Logic Layer (logic.py)**: Pure Python functions responsible for financial calculations (COGS, depreciation, margins) and data validation.
* **Data Access Layer (access_db.py)**: Orchestrates data retrieval and "enrichment" (merging raw DB rows with calculated metrics).
* **Tenant Security Layer**: Wrappers that inject the authenticated Tenant ID into every database operation.
* **Database Layer (MySQL)**: Stores data and executes logic via constraints and triggers.

---

## 3. Key Components

### A. Authentication & Authorization
* **Mechanism**: JWT (JSON Web Tokens) stored in HTTP-only cookies.
* **Middleware**: Intercepts every request to decode the JWT and extract the `user_id` and `tenant_id`, storing them in Flask's global context (`g`).
* **Isolation**: If a token is invalid or missing, the request is rejected before reaching any business logic.

### B. The Application Core
* **Blueprints**: The app is modularized by domain (routes, assets, products).
* **Logic Engine**: 
    * Calculates **Trip Costs**: Fuel (MPG/Distance), Labor (Drive vs. Load time), and Maintenance.
    * Calculates **Asset Costs**: Depreciation (Straight-line based on mileage) and Insurance allocation.
* **Enrichment**: Raw database rows are "enriched" with these calculated fields before being sent to the frontend.

### C. Database Interaction
* **Connection Pooling**: Uses `mysql.connector.pooling` to manage connections efficiently.
* **Scoped Access**: The system does not run raw SQL in the frontend. It uses "Scoped" functions that mandate the presence of `g.tenant_id`.
* **Inventory Automation**: Database triggers manage real-time inventory levels by adjusting supply and demand quantities whenever a manifest item is created or updated.



---

## 4. Data Flow

### Request Lifecycle
1.  **User Action**: User submits a form to create a new Route.
2.  **Middleware**: Validates JWT and sets `g.tenant_id`.
3.  **Controller**: Receives data, validates integrity via `logic.py`, and initiates the database call.
4.  **Tenant Enforcement**: The security layer retrieves `g.tenant_id`. If missing, it raises a `RuntimeError` to prevent data leakage.
5.  **Database**: Executes the `INSERT` using the provided Tenant ID.

### Financial Calculation Flow
When viewing a route, the system performs **Read-Time Aggregation**:
* Fetch Route Header and Manifest Items from DB.
* Fetch Vehicle details (MPG, Purchase Price).
* **Logic Layer** calculates:
    * $Depreciation = (Price - Salvage) / Life * TripMiles$.
    * $Labor = (DriveTime * Wage) + (LoadTime * Wage)$.
    * $COGS = \sum(Item Cost * Qty)$.
* Merge calculated values and render UI.

---

## 5. System Diagram

```mermaid
graph TD
    %% ==========================================
    %% 1. AUTHENTICATION (Disconnected)
    %% ==========================================
    subgraph Auth_System ["Auth System"]
        User((User))
        AuthBP[Auth Blueprint]
        TokenMgr[Token Manager]
        
        User -->|Login| AuthBP
        AuthBP -->|Mint JWT| TokenMgr
        TokenMgr -.->|Return Token| User
    end

    %% ==========================================
    %% 2. FLASK APPLICATION SERVER
    %% ==========================================
    subgraph Flask_App ["Flask Application"]
        style Flask_App fill:#e3f2fd,stroke:#1565c0
        
        Browser((Browser))
        Middleware[Middleware: Injects Tenant ID]

        %% --- PRESENTATION LAYER ---
        subgraph Presentation ["Presentation Layer"]
            style Presentation fill:#ffffff,stroke:#90caf9
            Blueprints[Blueprints]
            Templates[Jinja2 Templates]
        end

        %% --- SERVICE LAYER ---
        subgraph Service ["Service & Model Layer"]
            style Service fill:#fff3e0,stroke:#ffcc80
            AccessDB[access_db.py: The Bridge]
            Logic[logic.py: Math & Validation]
        end
        
        %% Internal Flask Flows
        Browser -->|1. HTTP Request| Middleware
        Middleware -->|2. Pass Request| Blueprints
        Blueprints -->|Render| Templates
        
        Blueprints -->|3. Get/Save Data| AccessDB
        AccessDB -->|4. Calculate Costs| Logic
    end

    %% ==========================================
    %% 3. DATABASE INTERFACE
    %% ==========================================
    subgraph DB_Package ["Database Package (db/)"]
        style DB_Package fill:#f5f5f5,stroke:#9e9e9e
        
        ScenarioMgr[scenario_management.py]
        
        subgraph Security ["Tenant Security Layer"]
            Scoped[scoped_read/write.py: Enforces Tenant ID]
        end
    end

    subgraph Storage ["Storage"]
        MySQL[(MySQL Database)]
    end

    %% Cross-Boundary Flows
    AccessDB -->|5. Complex Tx| ScenarioMgr
    AccessDB -->|6. Simple CRUD| Scoped
    ScenarioMgr -->|Reuse| Scoped
    
    Scoped -->|7. Secure SQL| MySQL

```

## 6. Security & Isolation Model
The system employs a **Shared Database, Shared Schema** multi-tenancy model.

* **Row-Level Security**: Every business table includes a `tenant_id` column to partition data.
* **Application-Level Enforcement**: The tenant security layer acts as a firewall. It is impossible to execute a database function from the frontend without passing through a "scoped" function that mandates an authenticated `tenant_id`.
* **Data Integrity**: Inventory triggers ensure that manifest changes are reflected accurately across supply and demand tables, preventing over-allocation of local food resources.

