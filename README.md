# Assignment #1 – UML Use Case Diagram
CEN4020 Software Engineering I
---

## Objective

Learn to construct a UML Use Case diagram from a textual description. Optionally, gain experience using a UML modeling tool.

This assignment assumes prior knowledge of:

* Object-Oriented Design (OOD)
* UML (Use Case Diagrams, Class Diagrams, etc.)
* Programming with OOD concepts

---

## Problem Statement

Draw a **Use Case Diagram** for an **E-Game Video Tournament**.

Your solution must **include at least the following actors** for a passing grade:

* **Player**: A person belonging to a team that participates in the tournament.
* **Team Captain**: Also a Player; each team has **one and only one Team Captain**.
* **Team**: Composed of Players and a Team Captain.
* **Game Administrator**: Manages gameplay; **cannot** be a Player, Team Captain, or part of any team.

---

## Minimum Use Case Scenarios

### All Players (including Team Captain):

* Register with the tournament
* Update personal information
* Look up tournament schedule
* Send message to other team members

### Team Captain:

* Assign team members to game positions (Add, Update, Delete)
* Register team
* Pay team registration fees

### Game Administrator:

* Verify teams
* Assign teams to game consoles (Add, Update, Delete)
* Create tournament schedule (Add, Update, Delete)

---

## Exception Cases (required minimum)

* **TimeOut**: Transaction took too long
* **TransactionAbort**: User aborted transaction
* **GameConsoleNotAvailable**
* **PaymentMethodRejected**

---

## Instructions

* Use any free UML modeling tool (e.g., Visual Paradigm).
* Submit only `.PDF` or `.DOCX` files (so they can be graded without specialized tools).
* Ensure you include **at least the minimum requirements** from the problem statement.
* You may add more actors, classes, or use case scenarios, but they must logically support the E-Game tournament.

---
## Demo
![E-Game Video Tournament Use Case Diagram](out/usecase/diagram.png)


---

## Grading Rubric

| Assessment Area                          | Points |
| ---------------------------------------- | ------ |
| Actors (minimum required)                | 10     |
| Additional actors (11–15)                | 15     |
| Actors properly placed                   | 15     |
| Use Cases (minimum required)             | 10     |
| Additional appropriate use cases (11–15) | 15     |
| Use cases associated properly            | 10     |
| Additional associations                  | 15     |
| Boundary boxes arranged / syntax         | 15     |
| `<<extend>>` (minimum cases)             | 10     |
| Additional exceptions properly inserted  | 15     |
| `<<include>>` incorporated (minimum 5)   | 5      |
| Additional `<<include>>` (6–10)          | 10     |

**Total:** 100 Possible Points