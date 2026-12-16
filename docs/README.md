# VitaVault Documentation

**An AI-powered Android health management application for tracking vital signs, managing medications, and identifying dietary restrictions.**

VitaVault is an Android application designed to help users manage important aspects of their personal health in one place. Combining traditional health tracking with AI-powered dietary analysis, the application helps users monitor their vitals, stay on top of medication schedules, and identify potential dietary conflicts.

Developed as a cross-functional team project between January and April 2025, using Agile development practices and an MVVM architecture.

## Key Features

### Symptom & Vital Tracking
- Track and manage personal health vitals.
- Keep health-related information organized within a centralized application.
- Data visualization of health trends

### Medication Management
- Manage medications and medication schedules.
- Automated medication reminders using Android's `AlarmManager`.
- Persistent reminder scheduling designed to survive device reboots.

### AI-Powered Dietary Analysis
- OCR-based text recognition for extracting information from food-related content.
- Integrated Google Gemini AI to analyze recognized text and identify potential dietary conflicts.
- Supports dietary considerations including:
  - Allergen identification
  - Halal dietary restrictions
  - Vegan dietary restrictions

### Medical Health History Reports
- Generate and download health reports that can be shared with your personal doctor




## Technology Stack

| Category | Technologies |
|---|---|
| Language | Java |
| Platform | Android |
| IDE | Android Studio |
| Backend / Cloud | Firebase |
| AI Integration | Google Gemini |
| Text Recognition | OCR |
| Background Scheduling | Android AlarmManager |
| Architecture | MVVM |
| Development Methodology | Agile |

## Architecture & Engineering

VitaVault follows the Model-View-ViewModel (MVVM) architectural pattern to separate application presentation, business logic, and data management.

The project was developed using Agile workflows, with a cross-functional team collaborating throughout the development lifecycle.

Key engineering areas included:
- Integrating external AI capabilities into an Android application.
- Implementing OCR-based text extraction and AI-assisted dietary analysis.
- Managing scheduled background tasks and persistent medication reminders.
- Structuring application components using MVVM principles.
- Coordinating development across a cross-functional team.

## Project Demonstration

[Watch the VitaVault Demonstration](https://youtu.be/MKyV_bUtN1Q)

