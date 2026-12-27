# CrisisSync 🚨

**A technology-driven crisis response and coordination platform designed to connect people in need with timely assistance, resources and community support.**

## Overview

CrisisSync aims to streamline emergency response by bringing together intelligent information extraction, location-based coordination and real-time communication.

The platform helps transform incoming crisis information into actionable insights, visualize relevant information geographically and coordinate assistance through a centralized interface.

## Key Features

- **AI-Powered Report Extraction:** Uses Google Gemini to extract structured information from crisis reports, making unstructured information easier to interpret and act upon.
- **Location-Based Visualization:** Integrates Leaflet maps to visualize relevant locations and support geographical awareness during crisis situations.
- **Real-Time Communication:** Uses socket-based communication to enable live updates and improve coordination between participants.
- **Proof-of-Help:** Provides a mechanism to document and verify assistance, encouraging transparency and accountability in community-driven relief efforts.
- **Centralized Coordination:** Brings essential crisis information and assistance workflows together in one platform.

## Tech Stack

| Technology | Purpose |
|---|---|
| React | Frontend interface |
| Google Gemini API | AI-powered report extraction |
| Leaflet | Interactive maps and location visualization |
| Socket.IO / WebSockets | Real-time communication |
| Node.js | Application services |
| Python | ML service |
| REST APIs | Communication between application components |

## Architecture

CrisisSync uses separate application services for its core functionality:

| Service | Port | Responsibility |
|---|---:|---|
| Real-time communication service | 5000 | Socket-based updates |
| ML service | 8000 | Machine learning functionality |
| Frontend | Project configuration | User interface and interactions |

The application integrates AI-powered report processing, geographical visualization and real-time coordination to support a unified crisis-response workflow.

## Getting Started

### Prerequisites

- Node.js and npm
- Python 3.x
- Git
- Google Gemini API key

### Installation

1. Clone the repository:

   ```bash
   git clone https://github.com/ShreyaaaSh12/CrisisSync.git
   ```

2. Navigate into the project:

   ```bash
   cd CrisisSync/shcrn-platform
   ```

3. Install the frontend dependencies:

   ```bash
   npm install
   ```

4. Configure the required environment variables using the provided environment template. Add your Gemini API key and other service configuration values.

5. Start the frontend and backend services using their respective project scripts and configuration.

   **Note:** The real-time communication service runs on port `5000`, and the ML service runs on port `8000`. Check the individual service directories for their installation and startup commands.

## Project Goals

- Improve the accessibility and organization of crisis information.
- Enable faster coordination through real-time updates.
- Leverage AI to reduce manual effort in processing incoming reports.
- Encourage transparent and verifiable community assistance.

## Future Enhancements

- Improved scalability for handling high-volume crisis reports.
- Enhanced verification and tracking of assistance requests.
- More advanced geographical insights and resource allocation.
- Stronger analytics for monitoring response effectiveness.

