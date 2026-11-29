# AuditForge

**Quality Audit Intelligence Platform**

AuditForge is an application designed to help organizations organize quality audits, manage evidence, review investigations, and access AI-powered audit guidance.

Our goal is to make audit information easier to manage and understand through one centralized platform.

## Features

### 1. Overview Dashboard
- Displays key audit statistics.
- Provides a summary of documents, findings, and evidence.
- Helps users understand the current audit status.

### 2. Investigations
- Organizes audit investigations and cases.
- Makes it easier to search and review case information.

### 3. Evidence Management
- Provides a centralized document library.
- Displays document processing statuses.
- Allows users to review extracted evidence.

### 4. AI Coach
- Answers audit-related questions.
- Provides guidance on quality processes.
- Helps users understand audit requirements and evidence.

## Technology Stack

| Technology | Purpose |
|---|---|
| SwiftUI | iOS application interface |
| Python | Backend development |
| FastAPI | Backend API |
| AI integration | Audit assistance and guidance |
| REST API | Communication between the app and backend |

## Application Design

AuditForge uses a dark interface with amber accents to create a clear, professional workspace.

## Project Structure

The project contains two main parts:

- **iOS Frontend:** Built with SwiftUI.
- **Backend:** Built with Python and FastAPI.

## Getting Started

### Requirements
- macOS
- Xcode
- Python 3
- Required Python dependencies
- API credentials for any external services you configure

### Running the Backend

1. Clone the repository:

   ```bash
   git clone YOUR_REPOSITORY_URL
   ```

2. Navigate into the project folder:

   ```bash
   cd AuditForge
   ```

3. Create a virtual environment:

   ```bash
   python3 -m venv .venv
   ```

4. Activate it:

   ```bash
   source .venv/bin/activate
   ```

5. Install the project dependencies:

   ```bash
   pip install -r requirements.txt
   ```

6. Configure your environment variables using a local `.env` file.

7. Start the FastAPI server:

   ```bash
   uvicorn app:app --reload
   ```

### Running the iOS App

1. Open the iOS project in Xcode.
2. Make sure the backend is running.
3. Configure the backend URL for your device or simulator.
4. Build and run the application.

## Project Goals

AuditForge was developed to explore how software engineering and AI can be used to improve quality audit workflows.

The project focuses on:
- Making audit information easier to access.
- Organizing evidence and investigations.
- Reducing the difficulty of understanding audit processes.
- Bringing AI assistance into a practical application.

## Future Improvements

- More advanced AI-powered audit analysis.
- Improved evidence extraction.
- Additional investigation tools.
- More detailed reporting and analytics.
- Stronger authentication and deployment support.

## Acknowledgements

Developed as part of a hackathon project.

**Built with SwiftUI, Python, FastAPI, and AI integration.**
