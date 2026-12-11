# SQL Injection – Completed Modules

## 1. What is SQL injection?
**Status:** Completed  
**Level:** Apprentice  
**Takeaway:** SQL injection happens when user input is interpreted as part of a SQL statement instead of as data only.

---

## 2. How to detect SQL injection vulnerabilities
**Status:** Completed (2/2)  
**Items:**
- How to detect SQL injection vulnerabilities
- SQL injection in different parts of the query

**Takeaway:** Injection can appear in different parts of a query. Detection often starts by submitting safe test inputs and observing errors or behaviour changes.

---

## 3. Retrieving hidden data
**Status:** Completed (3/3)  
**Items:**
- Retrieving hidden data
- Retrieving hidden data – Continued
- Lab: SQL injection vulnerability in WHERE clause allowing retrieval of hidden data

**Takeaway:** A crafted condition in a WHERE clause can make the query return rows the application normally hides.

---

## 4. Subverting application logic
**Status:** Completed (2/2)  
**Items:**
- Subverting application logic
- Lab: SQL injection vulnerability allowing login bypass

**Takeaway:** Injection can change logical checks (for example authentication) so the application takes an unintended path.

---

## 5. SQL injection UNION attacks
**Status:** Theory completed (2/2)  
**Items:**
- SQL injection UNION attacks
- SQL injection UNION attacks – Continued

**Takeaway:** `UNION` lets you append a second query. For it to work, the number of columns (and compatible data types) must match.

---

## 6. Determining the number of columns required
**Status:** Theory completed | Lab in progress  
**Items:**
- Determining the number of columns required
- Determining the number of columns required – Continued
- Lab: SQL injection UNION attack, determining the number of columns returned by the query ← **current**

**Goal of current lab:** Discover how many columns the backend query returns so a valid UNION SELECT can be built.
