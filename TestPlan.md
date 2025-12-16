# TestPlan

# Test Plan for Study Session Planner Assistant

This document provides 5 core test cases for validating the functionality of the MVP.

> **Note:** Difficulty level is now subject-wise, not topic-wise.

---

### Test Case 1 — Add Subjects (With Difficulty Levels)
* **Test Case ID:** TC01
* **Feature:** Subject Input

**Input:**
* Subject Name: Cloud Computing (Difficulty: Hard)
* Subject Name: DBMS (Difficulty: Medium)
* Subject Name: History (Difficulty: Easy)

**Steps:**
1.  Open the system.
2.  Enter subject names one by one.
3.  Select difficulty level for each subject.
4.  Submit the subject list.

**Expected Outcome:**
* All subjects should appear in the subject list with correct difficulty labels.
* System should store subjects for use in scheduling.

**Actual Outcome:**
* *(To be filled after system test)*

---

### Test Case 2 — Enter Topics for Subjects
* **Test Case ID:** TC02
* **Feature:** Topic Management

**Input:**
* **Cloud Computing** → Topics: Virtualization, AWS, Load Balancing
* **DBMS** → Topics: ERD, Normalization, SQL Joins

**Steps:**
1.  Choose a subject.
2.  Add topic names.
3.  Add multiple topics until finished.
4.  Repeat for other subjects.

**Expected Outcome:**
* All topics saved under correct subject.
* No difficulty required at topic level (inherited from subject).

**Actual Outcome:**
* *(To be filled after testing)*

---

### Test Case 3 — Enter Daily Availability
* **Test Case ID:** TC03
* **Feature:** Availability Collection

**Input Example:**
* Monday → Available 2 hours
* Tuesday → Available 1 hour
* Wednesday → Not Available
* Thursday → 3 hours
* Friday → 1.5 hours

**Steps:**
1.  System asks for weekly availability.
2.  User selects days and enters the number of study hours.
3.  Submit weekly availability.

**Expected Outcome:**
* System stores availability correctly.
* System rejects invalid values (e.g., negative hours, >24 hours).
* Days with “Not Available” should be recognized as 0 hours.

**Actual Outcome:**
* *(To be filled)*

---

### Test Case 4 — Exam Timetable Priority Handling
* **Test Case ID:** TC04
* **Feature:** Exam Order Priority

**Input:**
* Exam order entered as:
    1.  Cloud Computing
    2.  DBMS
    3.  History

**Steps:**
1.  Enter exam sequence in order.
2.  Submit the exam timetable.

**Expected Outcome:**
* Cloud Computing (first exam) gets the most study time early in the schedule.
* DBMS gets medium priority.
* History (Easy + last exam) gets least priority early on.
* System prioritizes subjects by exam date + difficulty.

**Actual Outcome:**
* *(To be filled)*

---

### Test Case 5 — Generate Study Schedule
* **Test Case ID:** TC05
* **Feature:** Schedule Generation

**Input:**
* Subjects with difficulty levels.
* Topics for each subject.
* Daily availability.
* Exam timetable.

**Steps:**
1.  Submit all inputs.
2.  Click “Generate Study Plan.”
3.  System processes and outputs the plan.

**Expected Outcome:**
* Hard subjects (e.g., Cloud) should appear more frequently and earlier.
* Topics should be distributed across days according to available hours.
* No day should exceed available time.
* Easy subject (e.g., History) should appear less often, later in the plan.
* Study plan is readable and correctly structured (Day 1 → Day 14).

**Actual Outcome:**
* *(To be filled)*