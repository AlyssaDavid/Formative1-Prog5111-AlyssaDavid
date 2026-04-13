# ChatApp – Formative 1 (PROG5111)

## 📌 Overview
ChatApp is a **console-based Java Maven application** developed in NetBeans.  
It demonstrates key programming constructs such as:
- Variables and scope
- Data types
- Classes, methods, and interfaces
- Operators and precedence
- Decisions (`if` statements)
- Loops
- Arrays
- Unit testing with JUnit

This project implements **Part 1: Registration and Login Feature** of the formative assessment.

---

## ⚙️ Features
### Registration
- Users create an account by entering:
  - Username (must contain `_` and be ≤ 5 characters)
  - Password (≥ 8 chars, includes uppercase, number, special character)
  - South African cell phone number (+27 format)
- Validation is performed using **regular expressions**.
- Clear success/error messages are returned.

### Login
- Users log in with their registered username and password.
- System verifies credentials and returns:
  - ✅ Success: `Welcome <FirstName>, <LastName> it is great to see you again.`
  - ❌ Failure: `Username or password incorrect, please try again.`

---

## 🧪 Unit Testing
JUnit tests are implemented to verify:
- Username formatting
- Password complexity
- Cell phone number validation
- Login success/failure

Tests use **assertEquals** and **assertTrue/False** with the rubric’s provided test data.

Run tests with:
```bash


QuickBlox – Beginner’s Guide to Chat App Architecture

JUnit Tutorial: YouTube – Unit Testing in NetBeans


mvn test
