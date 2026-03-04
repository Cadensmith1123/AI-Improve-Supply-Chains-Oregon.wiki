_Owner: David Foster| Last updated: 2026-03-04 | Status: Draft_

# Data Model & Schemas Business Layer

## Purpose
Document ERD-level entities, migration strategy, and seed data.

## Data DB Entities Business Layer
- locations: Holds addresses of relevant locations
  - tenant_id
  - location_id
  - name
  - type (Enum: 'Hub', 'Store', 'Farm')
  - address_street
  - city
  - state
  - zip_code
  - phone
  - latitude
  - longitude
  - avg_load_minutes
  - avg_unload_minutes

- demand (ignored for MVP, used in optimization)
  - tenant_id
  - demand_id
  - location_id
  - product_code
  - quantity_needed
  - max_price

- vehicles: Holds vehicle information
  - tenant_id
  - vehicle_id
  - name
  - mpg
  - vehicle_purchase_price
  - vehicle_estimated_yearly_milage
  - vehicle_estimated_salvage_value
  - annual_insurance_cost
  - annual_maintenance_cost
  - max_weight_lbs
  - max_volume_cubic_ft
  - storage_type (Enum: 'Dry', 'Ref', 'Frz', 'Multi')

- products_master: Junction table to organize supply and demand by product type
  - tenant_id
  - product_code
  - name
  - storage_type (Enum: 'Dry', 'Ref', 'Frz')

- manifest_items: Items loaded on a single shipment
  - tenant_id
  - manifest_item_id
  - scenario_id
  - supply_id
  - demand_id
  - item_name
  - quantity_loaded
  - snapshot_cost_per_item
  - snapshot_items_per_unit
  - snapshot_unit_weight
  - snapshot_unit_volume
  - snapshot_price_per_item

- supply: Available goods at warehouse (ignored for MVP, used in optimization)
  - tenant_id
  - supply_id
  - entity_id
  - location_id
  - product_code
  - quantity_available
  - unit_weight_lbs
  - unit_volume_cu_ft
  - items_per_handling_unit
  - cost_per_item

- entities: Specific farm info (ignored in MVP, used for potential profit share)
  - tenant_id
  - entity_id
  - name
  - entity_min_profit

- routes: Holds information for a specific route to facilitate different product mixes to and from the same locations.
  - tenant_id
  - route_id
  - name
  - origin_location_id
  - dest_location_id

- drivers: Holds information on driver wages
  - tenant_id
  - driver_id
  - name
  - hourly_drive_wage
  - hourly_load_wage

- scenarios: Holds information on one specific run of a route.
  - tenant_id
  - scenario_id
  - route_id
  - vehicle_id
  - driver_id
  - run_date
  - snapshot_driver_wage
  - snapshot_driver_load_wage
  - snapshot_vehicle_mpg
  - snapshot_gas_price
  - snapshot_depreciation_per_mile
  - snapshot_daily_insurance
  - snapshot_daily_maintenance_cost
  - snapshot_planned_load_minutes
  - snapshot_planned_unload_minutes
  - actual_load_minutes
  - actual_unload_minutes
  - snapshot_total_revenue

## Relationships (ERD notes)
- Manifest items link to scenarios via `scenario_id` with `ON DELETE CASCADE`.
- Manifest items link to supply and demand with `ON DELETE SET NULL`.
- Triggers automate inventory by adjusting supply and demand based on manifest changes.

## Migrations strategy
- Tool: TBD
- Rules: TBD

## Seed data
### Seed Data: Synthetic Dataset Generation

This procedure (`generate_synthetic_data`) initializes the database with a clean, realistic synthetic dataset for development, testing, and demos. It fully resets all core tables and repopulates them with consistent, interrelated data representing a small regional food logistics network.

---

### Reset Behavior
- Temporarily disables foreign key checks
- Truncates all core tables to ensure a clean state:
  - manifest_items
  - scenarios
  - routes
  - demand
  - supply
  - entities
  - vehicles
  - drivers
  - locations
  - products_master
- Re-enables foreign key checks after reset

---

### 1. Products
Defines a small catalog of products with differing storage requirements:
- Broccoli Crowns (Ref)
- Russet Potatoes (Dry)
- Apples (Ref)
- Ground Beef (Frz)

---

### 2. Locations
Creates a realistic geographic network with operational metadata:
- **Hub**
  - Portland Central Hub (20 min load/unload)
- **Farms**
  - Green River Farm (60 min load)
  - Red Barn Orchards (60 min load)
  - Valley Beef Ranch (45 min load)
- **Stores**
  - City Market Downtown (45 min unload)
  - Suburb Grocer (45 min unload)
  - Co-op Eastside (45 min unload)

---

### 3. Entities
Represents supplier organizations with minimum profit constraints:
- Green River Co-op (0 profit)
- Red Barn Orchards LLC (50 profit)
- Valley Ranchers Inc (100 profit)

---

### 4. Assets

#### Drivers
Creates a driver pool with distinct drive and load wages (e.g., Steve: $22/$15).

#### Vehicles
Defines a mixed fleet:
- Sprinter Van (Ref, 18.0 MPG)
- Box Truck A (Dry, 10.0 MPG)
- Reefer Truck Big (Frz, 8.5 MPG)

---

### 5. Supply
Links entities, locations, and products with specific unit weights, volumes, and costs.

---

### 6. Demand
Creates store demand specifying needed quantity and maximum price.

---

### 7. Routes
Defines Farm → Hub and Hub → Store routes.

---

### Completion
On successful execution, returns: `SUCCESS: Synthetic Data Generated`.

# Data Model & Schemas Authentication Layer

## Purpose
Document ERD-level entities.

## Data DB Entities Business Layer

- tenants: Holds tenant_id for access limitations
  - tenant_id (BIGINT PRIMARY KEY)
  - name
  - created_at

- users: Holds individual user data within tenants
  - user_id (BIGINT PRIMARY KEY)
  - tenant_id (Foreign Key)
  - username (Unique)
  - email (Unique)
  - password_hash
  - role (Default: 'User')
  - is_active (Default: TRUE)
  - created_at
  - updated_at

## Relationships (ERD notes)
- Users belong to a single Tenant.

## Migrations strategy
- Tool: TBD
- Rules: TBD

## Seed data
### No Seed data for this table currently.