FutureUIVision

+-------------------------------------------------------------+
|                   STUDY SESSION PLANNER                     |
+-------------------------------------------------------------+
| Welcome, Student!                                           |
|                                                             |
| [ Start Planning ]                                          |
|                                                             |
+-------------------------------------------------------------+

                     ▼ On Click

+-------------------------------------------------------------+
|                    ADD YOUR SUBJECTS                        |
+-------------------------------------------------------------+
| Enter Subject Name: [______________________]  [+ Add]       |
|                                                             |
| Subjects Added:                                             |
|  - Cloud Computing        [ Add Topics ] [ Remove ]         |
|  - DBMS                   [ Add Topics ] [ Remove ]         |
|  - History                [ Add Topics ] [ Remove ]         |
|                                                             |
| [ Next ]                                                     |
+-------------------------------------------------------------+

                     ▼

+-------------------------------------------------------------+
|                  ADD TOPICS FOR EACH SUBJECT                |
+-------------------------------------------------------------+
| Subject: Cloud Computing                                    |
| Topic Name: [________________] Difficulty: (Easy/Med/Hard)  |
|                     [ Add Topic ]                           |
|                                                             |
| Topics Added:                                               |
|  - Virtualization (Hard)                                    |
|  - Cloud Models (Easy)                                      |
|  - AWS Basics (Medium)                                      |
|                                                             |
| [ Previous ]                           [ Next ]            |
+-------------------------------------------------------------+

                     ▼

+-------------------------------------------------------------+
|                ENTER EXAM TIMETABLE (ORDER)                 |
+-------------------------------------------------------------+
| Drag to reorder subjects by exam date:                      |
|                                                             |
| 1. Cloud Computing   [↑][↓]                                 |
| 2. DBMS              [↑][↓]                                 |
| 3. History           [↑][↓]                                 |
|                                                             |
| (Top = Exam comes first → Highest Priority)                 |
|                                                             |
| [ Previous ]                         [ Next ]              |
+-------------------------------------------------------------+

                     ▼

+-------------------------------------------------------------+
|              ENTER YOUR DAILY AVAILABILITY                  |
+-------------------------------------------------------------+
| Select Day: (Mon/Tue/.../Sun)                               |
| Time Available: [ 2 hours 30 min ]                          |
| Time Slots:  [Morning □]  [Afternoon □]  [Night □]         |
|                                                             |
| Added:                                                      |
| - Monday: 2h (Night)                                        |
| - Tuesday: 1.5h (Afternoon)                                 |
|                                                             |
| [ Add More Days ]                                           |
|                                                             |
| [ Previous ]                         [ Generate Plan ]      |
+-------------------------------------------------------------+

                     ▼

+-------------------------------------------------------------+
|                      GENERATED STUDY PLAN                   |
+-------------------------------------------------------------+
| Week 1                                                      |
| ----------------------------------------------------------- |
| Monday                                                      |
|  - Cloud Computing → Virtualization (Hard) – 1 hr 30 min    |
|  - DBMS → Normalization (Medium) – 30 mins                  |
|                                                             |
| Tuesday                                                     |
|  - Cloud Computing → Cloud Models (Easy) – 45 mins          |
|                                                             |
| Week 2                                                      |
| ... (More days)                                             |
|                                                             |
| [ Download Plan ]   [ Regenerate ]   [ Start Again ]        |
+-------------------------------------------------------------+


# UI Sketch & Vision (Explanation)
## Vision

The UI is designed to be simple, clear, and student-friendly, minimizing cognitive load. Students already feel overwhelmed, so the interface must feel like a guided assistant rather than a complicated tool.

## Why This UI Works

### Step-by-step flow
The user completes the setup in small, manageable steps. This solves a major pain point—students feel confused when asked to plan everything at once.

### Modular Input Forms
Subjects → Topics → Exam Order → Availability
This mirrors how students naturally think about studying.

### Visual Priority Setting
The exam timetable reorder screen helps users assign priorities effortlessly.

### Minimalist Layout
Clean screens with consistent spacing prevent overload.

### Human-like Guidance
Buttons like “Add More”, “Next”, “Start Again” make the interface conversational.


## UI Flow Diagram

                  ┌───────────────────────┐
                  │       DASHBOARD        │
                  │  [Start Planning]      │
                  └───────────┬───────────┘
                              ▼
              ┌─────────────────────────────────┐
              │        SUBJECT ENTRY             │
              │ Add subjects → show list         │
              │ [Next]                           │
              └───────────┬─────────────────────┘
                          ▼
            ┌─────────────────────────────────────┐
            │      TOPIC ENTRY (Per Subject)       │
            │ Add topic + difficulty               │
            │ Loop until all subjects completed    │
            │ [Next]                               │
            └───────────┬─────────────────────────┘
                        ▼
           ┌───────────────────────────────────────┐
           │        EXAM TIMETABLE ENTRY            │
           │ Reorder subjects by exam date          │
           │ Priority automatically calculated      │
           │ [Next]                                 │
           └───────────┬───────────────────────────┘
                       ▼
        ┌───────────────────────────────────────────┐
        │       DAILY AVAILABILITY ENTRY             │
        │ Select days + hours + time slots           │
        │ (Morning / Afternoon / Night)              │
        │ [Generate Plan]                            │
        └───────────┬──────────────────────────────┘
                    ▼
         ┌──────────────────────────────────────────┐
         │          STUDY PLAN OUTPUT                │
         │ Shows 1–2 week schedule                   │
         │ Per subject, topic, difficulty, priority  │
         │ [Download] [Regenerate] [Start Again]     │
         └──────────────────────────────────────────┘


## Daily UI Design

# UI-Sketch-and-Vision.md

This sketch represents the "Phase 2" Mobile App version of StudyFlow, incorporating the AI-upload and Dashboard features described in the Roadmap.

```text
+--------------------------------------------------+
|  StudyFlow App             [Profile]  [Settings] |
+--------------------------------------------------+
|  Good Morning, Ali! ☀️                           |
|  "Focus on being productive, not busy."          |
+--------------------------------------------------+
|  [ 📸 Scan Exam Date Sheet ]  [ ➕ Manual Add ]  |
+--------------------------------------------------+
|                                                  |
|  📊 YOUR PROGRESS (Pie Chart)                    |
|      /---\                                       |
|     | 60% |  Cloud Computing (Hard)              |
|     \---/    History (Easy)                      |
|                                                  |
+--------------------------------------------------+
|  📅 TODAY'S SCHEDULE (Dec 07)                    |
|                                                  |
|  [ 10:00 AM ] 🔴 Cloud Comp: AWS EC2             |
|               [ Start Timer ⏳ ]                 |
|                                                  |
|  [ 02:00 PM ] 🟠 DBMS: Normalization             |
|               [ Mark Done ✅ ]                   |
|                                                  |
|  [ 08:00 PM ] 🟢 History: Revision               |
|               [ Reschedule ➡️ ]                  |
+--------------------------------------------------+
|  ⚠️ ALERTS:                                      |
|  - You are 2 hours behind on Cloud Computing!    |
|  - 100 students are studying "Docker" right now. |
+--------------------------------------------------+
|    [Home]    [Calendar]    [Stats]    [Social]   |
+--------------------------------------------------+