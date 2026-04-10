# Smart-Elevator-Control-ER-Diagram

## About the ER Diagram
Smart Elevator Control is a database design for LiftGrid Systems
built to manage intelligent elevator operations across
multi-building commercial complexes in India. It structures data
to handle buildings, floors, elevators, ride requests, dispatch
assignments, trip logs and maintenance records efficiently.

## Entities

**BUILDING**
- Top-level entity that holds all buildings on the platform
- Every floor, shaft and elevator belongs to a building
- Stores name, address, city, state and total floor count

**FLOOR**
- Represents each individual floor inside a building
- Stores floor number and label like Ground or Basement
- Referenced by ride requests, status tracking and trip logs

**ELEVATOR_SHAFT**
- Represents the physical vertical channel built into the building
- Separated from elevator to track shaft history independently
- Stores zone location and maximum load capacity

**ELEVATOR**
- Represents the elevator unit installed inside a shaft
- Stores only static config like brand, model and capacity
- Live state is kept separate in ELEVATOR_STATUS

**ELEVATOR_FLOOR_MAPPING**
- Junction table linking elevators to the floors they serve
- Resolves the many-to-many relationship between elevator and floor
- Stores access type like public, restricted or emergency only

**ELEVATOR_STATUS**
- Tracks the real-time operational state of each elevator
- Records current floor, direction and load percentage
- Each state change creates a new row preserving full history

**USERS**
- Represents passengers or operators using the platform
- Stores name, email, phone and user type
- Linked to floor requests they generate

**FLOOR_REQUEST**
- Captures every ride request raised from a floor
- Stores origin floor, destination floor and direction
- Tracks request status like pending, assigned or completed

**RIDE_ASSIGNMENT**
- Records the dispatch decision linking a request to an elevator
- Stores assignment method, estimated arrival time and status
- One request results in exactly one assignment

**RIDE_LOG**
- Immutable record of every completed elevator trip
- Stores pickup floor, dropoff floor and trip duration
- Used for performance analytics and operational audits

**MAINTENANCE_RECORD**
- Tracks every maintenance event per elevator and shaft
- Stores technician details, parts replaced and cost
- Append-only so full service history is always preserved

## Relationships

**BUILDING → FLOOR, ELEVATOR_SHAFT, ELEVATOR**
- One building contains many floors, shafts and elevators
- All three entities store building_id as a foreign key
- Acts as the root anchor for all other entities in the system

**ELEVATOR_SHAFT → ELEVATOR**
- One shaft holds one elevator at a time
- Multiple elevators can be linked to a shaft over time as units are replaced
- Keeps physical shaft data separate from the elevator unit

**ELEVATOR ↔ FLOOR via ELEVATOR_FLOOR_MAPPING**
- One elevator serves many floors and one floor is served by many elevators
- ELEVATOR_FLOOR_MAPPING resolves this many-to-many relationship
- Each row can define unique access rules per elevator-floor combination

**ELEVATOR → ELEVATOR_STATUS and MAINTENANCE_RECORD**
- One elevator has many status records building a full state history over time
- One elevator also has many maintenance records across its service life
- Neither table overwrites existing data ensuring clean historical tracking

**USERS → FLOOR_REQUEST → RIDE_ASSIGNMENT → RIDE_LOG**
- A user generates a floor request by calling an elevator from a floor
- The request is assigned to an elevator creating one ride assignment
- The completed trip is then recorded as one ride log entry for that assignment
