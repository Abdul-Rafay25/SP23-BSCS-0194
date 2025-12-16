# ReleaseRoadmap

## Title: Product Evolution & Release Roadmap

### 1. Introduction
This roadmap outlines the strategic evolution of the **StudyFlow** assistant. Moving beyond the current MVP, the focus shifts from manual data entry to AI-driven automation, data persistence, and intelligent performance analytics.

---

### 2. Phase 1: Short-Term (0 – 3 Months)
**Focus:** Visual Insights, Data Safety, and Basic Automation.
*Goal: Improve the immediate user experience and fix the "data loss on refresh" issue.*

#### Data Backup & Persistence:
    * Implement **Local Storage** so students don't lose their schedule when closing the browser.
    * Add a "Download JSON" feature for manual backup.

#### Smart Dashboard with Visualizations:
    * **Pie Charts:** Visual breakdown of "Time vs. Subject" to show students where their effort is going.
    * **Difficulty Analysis:** A bar graph showing the ratio of Hard/Medium/Easy topics per subject.

#### Automatic Difficulty Averaging:
    * The system will automatically calculate an **"Overall Course Difficulty"** score.
    * *Logic:* Instead of the user guessing, the system averages the difficulty of all topics within a subject to assign a precise weight to that subject.
#### Export Options:
    * Generate a PDF or Image version of the schedule for easy printing or mobile wallpaper use.

---

### 3. Phase 2: Mid-Term (3 Months – 1 Year)
**Focus:** AI Integration and "Smart" Prioritization.
*Goal: Remove manual entry and optimize grades using advanced logic.*

#### AI Timetable Extraction (OCR/Vision):
    * **Feature:** Users upload an image of their official Exam Datasheet.
    * **Tech:** Integration with AI Vision APIs (e.g., Tesseract or OpenAI Vision) to automatically extract subject names, dates, and times, eliminating manual typing.

#### Dynamic Priority System (Smart-Weighting):
    * **Feature:** Context-aware scheduling for the First Exam.
    * **Logic:** If the *First Exam* is "Easy," the system will allocate just enough time to pass, while reserving the bulk of the study blocks for "Hard" exams that follow immediately after.
    * *Current MVP:* Gives strict priority to the soonest exam.
    * *Evolution:* Gives priority to the *riskiest* exam.

#### Cloud Accounts & Sync:
    * User login system (Google Auth) with cloud database storage.
    * Allows switching between laptop (planning) and mobile (tracking).

---

### 4. Phase 3: Long-Term (1 Year – 2 Years)
**Focus:** Predictive Analytics and Ecosystem.
*Goal: Transform from a "Planner" to a "Performance Coach".*

#### Historical Performance Tracking:
    * **Feature:** Dashboard showing "Planned vs. Actual" performance.
    * **Insight:** The AI learns the user's speed. (e.g., *"You usually take 20% longer on Math topics than planned. Future schedules will auto-adjust to add buffer time."*)

#### Adaptive Rescheduling:
    * If a student misses a session, the system automatically recalculates the remaining days to redistribute the missed workload without user intervention.

#### Gamification & Streaks:
    * Badges for consistency (e.g., "7-Day Streak") to maintain motivation over long semesters.

---

### 5. Summary Matrix

| Feature        | Phase 1 (0-3 Mos)  | Phase 2 (1 Year)         | Phase 3 (2 Years)   |
| :---           | :---               | :---                     | :---                |
| **Data Entry** | Manual Typing      | **AI Image Upload**      | Voice Commands      |
| **Logic**      | Date-Sorted Greedy | **Dynamic Risk-Based**   | Predictive/Adaptive |
| **Storage**    | Local Browser      | Cloud Database           | Multi-Device Sync   |
| **Analytics**  | **Pie Charts**     | Subject Difficulty Score | Historical Trends   |