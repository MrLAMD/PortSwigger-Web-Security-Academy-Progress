# PortSwigger Web Security Academy – Progress Log

**Student:** Likhona Avumile Mtengwana Dakuse  
**Focus:** SQL Injection learning path  
**Last updated:** December 2026

---

## Purpose

This repository tracks what I have completed on the PortSwigger Web Security Academy. It is a learning log, not a solutions dump. The goal is to record progress, key concepts, and short reflections so the work stays visible and reviewable.

---

## Completed so far (SQL Injection)

### 1. What is SQL injection?
- Status: **Completed**
- Core idea: Understanding how user input can change the meaning of a SQL query when it is not handled safely.

### 2. How to detect SQL injection vulnerabilities
- Status: **Completed** (2/2)
  - How to detect SQL injection vulnerabilities
  - SQL injection in different parts of the query
- Core idea: Finding injection points and recognising different contexts (WHERE clause, etc.).

### 3. Retrieving hidden data
- Status: **Completed** (3/3)
  - Retrieving hidden data
  - Retrieving hidden data – Continued
  - **Lab:** SQL injection vulnerability in WHERE clause allowing retrieval of hidden data
- Core idea: Using injection to bypass filters and return data that the application did not intend to show.

### 4. Subverting application logic
- Status: **Completed** (2/2)
  - Subverting application logic
  - **Lab:** SQL injection vulnerability allowing login bypass
- Core idea: Changing application behaviour (for example login checks) through crafted input.

### 5. SQL injection UNION attacks
- Status: **Completed** (theory 2/2)
  - SQL injection UNION attacks
  - SQL injection UNION attacks – Continued
- Core idea: Using `UNION` to combine the original query result with results from another query, so you can extract extra data.

### 6. Determining the number of columns required
- Status: **In progress**
  - Determining the number of columns required (theory) – Completed
  - Determining the number of columns required – Continued – Completed
  - **Lab:** SQL injection UNION attack, determining the number of columns returned by the query – **Current lab**

---

## Currently working on

**Lab:** SQL injection UNION attack – determining the number of columns returned by the query (Practitioner level)

Goal of the lab: Find out how many columns the original query returns so that a `UNION SELECT` can be constructed correctly.

Common techniques practised here:
- `ORDER BY n` to find the highest valid column index
- `UNION SELECT NULL, NULL, ...` to match the column count

---

## How I use this repo

- Tick off modules as they are finished
- Add short notes after labs (what the goal was, what worked, what was confusing)
- Keep everything honest – struggle is part of the record

---

## Folder structure

```
PortSwigger-Web-Security-Academy-Progress/
├── README.md
├── 01-SQL-Injection/
│   ├── Completed-Modules.md
│   └── Lab-Notes/
│       └── (notes added after each lab)
└── Progress-Tracker.md
```

---

**Related learning:** TryHackMe Advent of Cyber (Days 1–10 completed) + broader cybersecurity portfolio on GitHub.
