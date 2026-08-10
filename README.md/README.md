# CampusTrack - Student Result Management System

## 1. Project Description

CampusTrack is a simple Java-based Student Result Management System.

The system collects student details, course information, subject marks, attendance percentage, and semester fee details. It calculates the total marks, average, academic result, grade, attendance status, fee status, and final semester status.

The system also displays reasons when the semester is not cleared.

---

## 2. Features

* Student ID and student name input
* Age validation
* Course selection
* Course-wise semester fee
* Java, SQL, and Aptitude marks input
* Marks validation
* Total marks calculation
* Average calculation
* Academic result calculation
* Grade calculation
* Attendance validation
* Attendance status calculation
* Semester fee validation
* Fee balance calculation
* Fee status calculation
* Final semester clearance status
* Display reasons when semester is not cleared
* Student Semester Report

---

## 3. Technologies Used

* Java
* Scanner
* if-else statements
* switch statement
* while loop
* Ternary operator
* String
* Arithmetic operators

---

## 4. Course and Semester Fee

| Course                | Semester Fee |
| --------------------- | -----------: |
| BCA                   |      ₹30,000 |
| B.Sc Computer Science |      ₹35,000 |
| B.E/B.Tech            |      ₹50,000 |

---

## 5. Academic Result Rules

A student passes academically only when all three subjects have marks of at least 35.

* Java >= 35
* SQL >= 35
* Aptitude >= 35

If all conditions are satisfied:

`Academic Result = PASSED`

Otherwise:

`Academic Result = FAILED`

---

## 6. Grade Rules

| Condition                | Grade |
| ------------------------ | ----- |
| Academic Result = FAILED | F     |
| Average >= 75            | A     |
| Average >= 60            | B     |
| Average >= 50            | C     |
| Average < 50             | D     |

---

## 7. Attendance Rules

* Attendance >= 75% → SUFFICIENT
* Attendance < 75% → SHORTAGE

---

## 8. Fee Rules

The system calculates:

`Fee Balance = Semester Fee - Fee Paid`

* Fee Balance = 0 → CLEARED
* Fee Balance > 0 → PENDING

---

## 9. Semester Clearance Rules

The semester is cleared only when all three conditions are satisfied:

1. Academic Result = PASSED
2. Attendance >= 75%
3. Fee Balance = 0

If all conditions are satisfied:

`SEMESTER CLEARED`

Otherwise:

`SEMESTER NOT CLEARED`

---

## 10. Input Validation

The system validates the following inputs:

### Age

Valid age range:

`16 to 30`

### Course Choice

Valid choices:

`1 to 3`

### Subject Marks

Valid marks range:

`0 to 100`

### Attendance

Valid range:

`0% to 100%`

### Fee Paid

Fee paid cannot be negative or greater than the semester fee.

---

## 11. Project Structure

```text
Third-PRD/
│
├── README.md
│
├── src/
│   └── Main.java
│
├── pseudocode/
│   └── pseudocode.txt
│
└── output/
    ├── test-case-1.txt
    ├── test-case-2.txt
    ├── test-case-3.txt
    ├── test-case-4.txt
    └── test-case-5.txt
```

---

## 12. How to Run

Open the project in VS Code.

Open the terminal and navigate to the `src` folder.

Compile the program:

```bash
javac Main.java
```

Run the program:

```bash
java Main
```

Enter the requested values according to the test cases.

---

## 13. Test Cases

The project contains five test cases covering different scenarios:

| Test Case   | Scenario                            |
| ----------- | ----------------------------------- |
| Test Case 1 | Semester Cleared                    |
| Test Case 2 | One Subject Failed                  |
| Test Case 3 | Boundary Values                     |
| Test Case 4 | Attendance Shortage and Fee Pending |
| Test Case 5 | Invalid Input Validation            |

The complete console output for each test case is stored separately in the `output` folder.

---

## 14. Output

The system generates a Student Semester Report containing:

* Student details
* Course details
* Subject marks
* Total marks
* Average
* Academic result
* Grade
* Attendance status
* Semester fee
* Fee paid
* Fee balance
* Fee status
* Final semester status
* Reasons for non-clearance

---

## 15. Author

Student Result Management System developed as part of the CampusTrack project.

```
```
