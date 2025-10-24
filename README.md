# Property Preservation Services

This project implements a comprehensive property maintenance and preservation platform on the blockchain. Designed for property preservation companies managing vacant or foreclosed properties, the contract handles inspection scheduling, repair coordination, and winterization tracking.

## How It Works

Property managers register properties on-chain with owner details and status tracking. The platform coordinates inspections by assigning inspectors and recording their findings. When repairs are needed, the system creates repair orders with cost estimates, assigns contractors, and tracks completion. Winterization status gets recorded separately to ensure seasonal maintenance compliance.

## Key Features

- Property registration with address and ownership tracking
- Inspection scheduling and report submission workflow
- Repair order management from creation through contractor assignment to completion
- Winterization status tracking for seasonal property protection
- Role-based access control for administrators, inspectors, and contractors

The contract uses three separate maps for properties, inspections, and repair orders, keeping data well-organized and independently queryable.
