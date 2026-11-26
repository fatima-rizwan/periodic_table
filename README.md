 <div align="center">

# ⚛️ Periodic Table Database

### A PostgreSQL Database Project with Bash Element Lookup

<p>
  <img src="https://img.shields.io/badge/PostgreSQL-Database-4169E1?style=for-the-badge&logo=postgresql&logoColor=white" alt="PostgreSQL"/>
  <img src="https://img.shields.io/badge/Bash-Scripting-4EAA25?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash"/>
  <img src="https://img.shields.io/badge/SQL-Queries-CC2927?style=for-the-badge&logo=sqlite&logoColor=white" alt="SQL"/>
  <img src="https://img.shields.io/badge/freeCodeCamp-Project-0A0A23?style=for-the-badge&logo=freecodecamp&logoColor=white" alt="freeCodeCamp"/>
</p>

**Organizing chemical element data with relational database design and command-line scripting.**

</div>

---

## 📌 Overview

This project is part of the **freeCodeCamp Relational Database Certification**. It involves building and managing a PostgreSQL database containing information about the first ten chemical elements.

A Bash script allows users to retrieve element information by entering an atomic number, chemical symbol, or element name.

## ✨ Features

- Search elements using atomic number, symbol, or name.
- Store element information in a structured PostgreSQL database.
- Organize element categories using a separate `types` table.
- Establish primary key and foreign key relationships.
- Maintain unique and non-null element names and symbols.
- Retrieve atomic mass, melting point, and boiling point.
- Handle missing arguments and invalid element searches.

## 🛠️ Tech Stack

<div align="center">

| Technology | Purpose |
|:---:|:---|
| **PostgreSQL** | Relational database management |
| **SQL** | Database creation, queries, and data manipulation |
| **Bash** | Command-line element lookup program |
| **Git** | Version control and project tracking |

</div>

## 🗄️ Database Structure

The database contains three tables:

| Table | Description |
|:---:|:---|
| `elements` | Stores atomic numbers, symbols, and element names |
| `properties` | Stores atomic mass, melting point, boiling point, and type IDs |
| `types` | Stores element categories such as metal, metalloid, and nonmetal |

### Database Relationships

- `elements.atomic_number` is the primary key of the elements table.
- `properties.atomic_number` references `elements.atomic_number`.
- `properties.type_id` references `types.type_id`.

## 📂 Project Structure

```text
periodic_table/
│
├── element.sh
├── periodic_table.sql
└── README.md
```

| File | Description |
|:---|:---|
| `element.sh` | Bash script for searching chemical elements |
| `periodic_table.sql` | PostgreSQL database dump |
| `README.md` | Project documentation |

## 🚀 Usage

### 1. Clone the Repository

```bash
git clone https://github.com/fatima-rizwan/periodic_table.git
cd periodic_table
```

### 2. Import the Database

```bash
psql --username=freecodecamp < periodic_table.sql
```

### 3. Make the Script Executable

```bash
chmod +x element.sh
```

### 4. Search for an Element

You can search using an atomic number:

```bash
./element.sh 1
```

Using a chemical symbol:

```bash
./element.sh H
```

Or using an element name:

```bash
./element.sh Hydrogen
```

### Example Output

```text
The element with atomic number 1 is Hydrogen (H). It's a nonmetal, with a mass of 1.008 amu. Hydrogen has a melting point of -259.1 celsius and a boiling point of -252.9 celsius.
```
## ⚛️ Supported Elements

The database currently contains these ten elements:

<div align="center">

| Atomic Number | Symbol | Element | Type |
|:---:|:---:|:---|:---:|
| 1 | H | Hydrogen | Nonmetal |
| 2 | He | Helium | Nonmetal |
| 3 | Li | Lithium | Metal |
| 4 | Be | Beryllium | Metal |
| 5 | B | Boron | Metalloid |
| 6 | C | Carbon | Nonmetal |
| 7 | N | Nitrogen | Nonmetal |
| 8 | O | Oxygen | Nonmetal |
| 9 | F | Fluorine | Nonmetal |
| 10 | Ne | Neon | Nonmetal |

</div>

## 📚 Key Learning Outcomes

- Creating and modifying relational database tables.
- Working with SQL constraints and data types.
- Establishing primary key and foreign key relationships.
- Inserting, updating, and deleting database records.
- Retrieving related data using SQL JOIN operations.
- Writing Bash scripts that interact with PostgreSQL.
- Managing project changes using Git and GitHub.

---

## 🔗 Database Design

The database follows a relational structure with three connected tables:

- **elements:** Stores atomic numbers, chemical symbols, and names.
- **properties:** Stores atomic masses, melting points, boiling points, and type IDs.
- **types:** Stores the three element categories: metal, metalloid, and nonmetal.

Primary keys, foreign keys, UNIQUE constraints, and NOT NULL constraints help maintain data integrity.
EOF

## ⚠️ Input Validation

The Bash program handles different input situations:

- No argument: asks the user to provide an element.
- Valid argument: displays the element's complete information.
- Invalid argument: displays a not-found message.

The program accepts atomic numbers, chemical symbols, and element names.
EOF

<div align="center">

### 🎓 Certification Project

**freeCodeCamp — Relational Database Certification**

Built with 💜 using PostgreSQL, SQL, and Bash.

</div>
## 🔒 Data Integrity

The database uses constraints to maintain accurate and consistent records:

- Primary keys uniquely identify records in all three tables.
- Element names and symbols must be unique.
- Each property record references an existing element through `atomic_number`.
- Each property record references a valid element category through `type_id`.
- The `properties.type_id` column defaults to `3` when no type is specified.

## 🔎 Element Search Examples

The `element.sh` script supports searching by atomic number, chemical symbol, or element name.

Examples:

```bash
./element.sh 1
./element.sh He
./element.sh Carbon


```text
Each search retrieves the matching element's details from the PostgreSQL database.

## 🧪 Database Verification

After importing the database, verify its records using PostgreSQL:

```sql
SELECT * FROM elements;
SELECT * FROM properties;
SELECT * FROM types;

## 🎓 Project Completion

This project demonstrates practical skills in:

- Relational database design using PostgreSQL.
- Writing SQL queries and managing database relationships.
- Automating database searches with Bash.
- Using Git for version control and project tracking.
