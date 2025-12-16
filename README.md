[![Review Assignment Due Date](https://classroom.github.com/assets/deadline-readme-button-22041afd0340ce965d47ae6ef1cefeee28c7c493a6346c4f15d667ab976d596c.svg)](https://classroom.github.com/a/yM04qDRO)


# StudyPlanner Pro - AI-Powered Multi-Course Study Planner

## 📚 Project Overview

**StudyPlanner Pro** is an intelligent web application that generates personalized multi-course study plans using AI. It helps students balance multiple subjects, allocate time based on priority, and optimize their study schedules for maximum efficiency.

---

## ✨ Key Features

### 🎯 Smart Course Management
- **Multi-Course Support**: Plan study schedules for multiple courses simultaneously.
- **Priority-Based Allocation**: Courses with high priority (>70 weight) automatically get **15% extra revision time**.
- **Intelligent Time Distribution**: AI-powered balanced scheduling across all courses.
- **Customizable Intensity**: Choose from Light, Standard, or Intensive study plans.

### 🎨 User-Friendly Interface
- **Interactive Course Builder**: Add, remove, and prioritize courses with visual feedback.
- **Real-Time Preview**: See time allocation percentages updates instantly as you adjust priorities.
- **Visual Selection**: Course difficulty and plan intensity selections are **highlighted with a blue theme** to ensure clear state visibility.
- **Responsive Design**: Works seamlessly on desktop and mobile devices.

### 📊 Advanced Features
- **Daily Schedule View**: Detailed hour-by-hour study plans.
- **Course Analytics**: Visual breakdown of time allocation per course.
- **Study Tips & Recommendations**: AI-generated study strategies.
- **Export Options**: Download plans as JSON or print schedules.
- **Sample Plans**: Pre-loaded examples for quick testing.

---

## 🛠 Technology Stack

### **Backend (Node.js)**
* **Express.js** - Web framework
* **CORS** - Cross-origin resource sharing
* **dotenv** - Environment configuration
* **GROQ API** - AI-powered study plan generation
* **AI Support** - Multiple Models (Llama 3.3, Gemma2, etc.)

### **Frontend (React)**
* **React 18** - UI library
* **Vite** - Build tool
* **Tailwind CSS** - Styling
* **Lucide React** - Icons
* **Fetch API** - HTTP requests

---

## 🚀 Quick Start

### Prerequisites
* Node.js (v16 or higher)
* npm or yarn
* GROQ API key (Get a free key at [console.groq.com](https://console.groq.com))

### Installation

1. **Clone the repository**
   ```bash
   git clone <repository-url>
   cd studyplanner-pro



## In Frontend
   In terminal write {cd frontend}
   then write {npm install}
   then write {npm run dev}

## In backend
   In terminal write {cd backend}
   then write {npm install}
   then write {node server.js}

## Input 
- User will first tell its acedemic goal (Quiz, Exam Preperation or semester project )
- Then the user wil add course title and then topic with there priority level and difficulty level 
- then will select study duration and daily study time he can give and then preferred days availability
- and then after selecting plan intensity he will generate 

## Output 
- The user will get a customized schedule  