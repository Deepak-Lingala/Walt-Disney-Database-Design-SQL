# Walt Disney Company Database Management System

A relational database system modeling The Walt Disney Company's enterprise operations across film studios, theme parks, streaming services, and corporate divisions.

---

## Project Overview

This database was developed for INFO 579 Database Management Systems at the University of Arizona (Fall 2025). The system models Disney's global operations including Marvel Studios, Pixar, Lucasfilm, ESPN, ABC, Disney+, Hulu, and theme parks worldwide.

---

## Technical Specifications

- **Database**: MySQL 8.0+
- **Tables**: 25 normalized tables (3NF/BCNF)
- **Records**: 400+ across all entities
- **Entities**: 10 strong, 7 weak, 8 junction tables
- **Business Domains**: HR, Production, Theme Parks, Merchandise, Streaming, Corporate Relations, Finance

---

## Schema Overview

### Key Entities

- **COMPANY** (20 records): Disney subsidiaries including Marvel, Pixar, Disney+, ESPN, ABC
- **EMPLOYEE** (20 records): Executives with salaries ranging $120K-$1.5M
- **MOVIEPRODUCTION** (20 films): Productions from Snow White ($1.5M) to Avengers: Endgame ($356M)
- **ATTRACTIONS** (20 rides): Theme park attractions across 6 global parks
- **SUBSCRIBER** (22 records): Streaming and membership customers
- **STOCKHOLDER** (20 records): Institutional and individual investors
- **CLIENT** (20 records): Business partners like McDonald's, Netflix, Apple, Hasbro

### Junction Tables

- **SHAREHOLDING**: Investment relationships with holdings from 500K to 20M shares
- **SUBSCRIPTION**: Active subscriptions across Disney+, Hulu, ESPN+
- **COMPANYMERCHANDISE**: Inventory tracking (97-485 units per product)
- **COMPANY_MOVIEPRODUCTION**: Film funding relationships

---

## Business Queries

### Query 1: Visitor Transaction Analysis
Analyzes customer engagement using INNER JOIN and aggregates to identify high-value repeat visitors.

### Query 2: Executive Compensation Analysis
Uses subqueries to identify employees earning above company average for retention planning.

### Query 3: Subscription Lifecycle Management
LEFT OUTER JOIN with CASE statements to classify subscribers as Active, Expired, or Churned.

### Query 4: Production Portfolio Gaps
NOT IN subquery identifies companies not involved in film production.

### Query 5: Unified Stakeholder Directory
UNION operation consolidates employee, client, and stockholder contacts.

### Query 6: Cross-Selling Opportunities
NOT EXISTS finds streaming subscribers who never visited parks.

---

## Key Skills Demonstrated

### SQL Techniques

- Multi-table joins (INNER, LEFT OUTER)
- Subqueries (single-row, multiple-row, correlated)
- Aggregate functions (COUNT, SUM, AVG, MIN, MAX)
- CASE expressions and date functions
- Set operations (UNION)
- Existence testing (NOT IN, NOT EXISTS)

### Database Design

- Normalization to 3NF/BCNF
- Composite primary keys
- Foreign key constraints
- Multi-valued attribute resolution
- Junction table design for many-to-many relationships

---

## Setup Instructions

1. Clone the repository

```bash
git clone https://github.com/Deepak-Lingala/Walt-Disney-Database-Design-SQL.git
