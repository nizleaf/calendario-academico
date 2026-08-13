# School Schedule Allocator (CALENDARIO)

A web-based academic scheduling system developed as a Capstone Project (TCC). The application automates the distribution and allocation of class schedules based on course workload, shift constraints, and teacher availability.

> **Note on Project Scope:** This repository is a collaborative academic project. My primary role was **Backend Architecture, Database Modeling, and Core Allocation Logic**. The frontend interface was built using Bootstrap and AI-assisted layout tools.

---

## Key Features & Core Logic

- **Smart Automated Allocation:** Distributes class sessions across a visual calendar without schedule collisions.
- **Dynamic Reallocation:** Allows manual override and reallocation of scheduled classes at any time.
- **Resource Constraints Management:**
  - **Workload Compliance:** Automatically calculates and allocates total class hours based on the subject's required workload.
  - **Shift & Availability Rules:** Maps classes to 4-hour time blocks (shifts) while matching teacher availability.
  - **Distribution Limits:** Ensures a maximum of **1 class per subject per day** to optimize learning distribution.

---

## Core Domain Entities

The backend engine revolves around three primary entities:
1. **Subjects (`materias`):** Stores workload, subject metadata, and target shift.
2. **Professors (`professores`):** Stores professor availability and assigned subjects.
3. **Classes (`aulas`):** The generated entity representing an allocated 4-hour class session tied to a subject, professor, and calendar slot.

---

## Tech Stack

- **Backend Logic:** PHP
- **Database:** MySQL
- **Frontend / UI:** HTML5, CSS3, JavaScript, Bootstrap

---

## Project Structure

```text
CALENDARIO/
├── alocacao/       # Core scheduling logic and allocation algorithms
├── bd/             # Database connection and SQL query scripts
├── forms/          # Form processing and input validation
├── templates/      # Layout templates and components
├── css/            # Style sheets
├── images/         # Static assets
├── conexao.php     # Database connection driver
├── createtables.php# Database initialization and schema creation
├── index.php       # Application entry point
└── navbar.php      # Global navigation component
