# Paw Sense – An Intelligent Pet Health and Care Support System.

## 1. Project Overview

Paw Sense is an AI-powered pet care management platform developed to provide pet owners with a centralized interface for managing pet-related information and accessing interactive pet-care assistance. The platform is designed for dogs and cats and integrates pet profile management, food analysis, breed-related information, wellness visualizations, veterinary document management, and conversational AI assistance.

The application combines a browser-based frontend with a Python backend and a locally hosted Large Language Model (LLM) through Ollama. Its objective is to make pet-care information more accessible through an integrated and user-friendly digital platform.

## 2. Key Features

### 2.1 Pet Profile Management
- View and switch between pet profiles.
- Access pet-related information through a centralized dashboard.
- Navigate between different pet-care modules.

### 2.2 PawsAI – Conversational Assistant
- Provides a natural-language interface for pet-care-related queries.
- Uses a locally hosted Llama 3.2 model through Ollama.
- Processes user prompts through the Python backend and displays generated responses.

### 2.3 Food Scanner
- Supports image uploads through the food-scanning interface.
- Displays estimated nutritional information using predefined food profiles and calculation logic.
- Presents food-related information, including calorie and nutritional estimates.

### 2.4 Breed Identification
- Provides an image-upload interface for exploring pet breed information.
- Uses image-based heuristic processing and predefined mappings to generate breed-related outputs.

### 2.5 Health and Wellness Dashboard
- Displays wellness indicators such as heart rate, activity, and sleep.
- Includes animated ECG and GPS-style visualizations.
- Provides an organized interface for viewing wellness-related information.

*Note: The health indicators and telemetry visualizations in the current prototype use simulated values and are not connected to physical monitoring devices.*

### 2.6 Veterinary Report Management
- Provides an interface for uploading veterinary-related documents.
- Organizes document-related interactions within the application.

### 2.7 Additional Modules
- Pet Locker interface for pet-related information.
- Grooming and wellness section.
- Additional interactive tools for pet-care management.

## 3. Technology Stack

| Layer | Technologies |
|---|---|
| Frontend | HTML5, CSS3, JavaScript |
| Backend | Python |
| Web Server | Python HTTP Server |
| AI Runtime | Ollama |
| Language Model | Llama 3.2 |
| Image Processing | JavaScript-based heuristic processing |
| Communication | HTTP API requests |

## 4. System Architecture

Paw Sense follows a three-layer local architecture consisting of the presentation layer, backend server, and AI processing layer.

```text
             USER
               |
               v
       PRESENTATION LAYER
       HTML, CSS, JavaScript
               |
               v
          BACKEND LAYER
           Python Server
            server.py
               |
               v
        AI PROCESSING LAYER
             Ollama
          Llama 3.2 Model
               |
               v
       GENERATED AI RESPONSE
               |
               v
        PAWSAI CHAT INTERFACE
```

The frontend manages user interactions and displays application information. The Python server handles static file delivery and forwards AI-related requests to the local Ollama service. The language model processes the submitted prompts and returns responses to the frontend.

## 5. Installation and Execution

### 5.1 Prerequisites

Ensure that the following software is installed:

- Python 3.10 or later
- Ollama
- Llama 3.2 model
- A modern web browser

### 5.2 Clone the Repository

```bash
git clone <YOUR_GITHUB_REPOSITORY_URL>
cd <YOUR_REPOSITORY_FOLDER>
```

### 5.3 Install Dependencies

```bash
pip install -r requirements.txt
```

### 5.4 Download the Language Model

```bash
ollama pull llama3.2
```

### 5.5 Configure the Server

Before execution, open `server.py` and update the `WEB_DIR` variable to the local directory containing the project's `index.html` file.

```python
WEB_DIR = r"C:\path\to\your\Paw-Sense"
```

Replace the example path with the actual project directory.

### 5.6 Start the Ollama Service

```bash
ollama serve
```

If Ollama is already running as a background service, this step can be skipped.

### 5.7 Run the Application

From the project directory, execute:

```bash
python server.py
```

### 5.8 Access the Application

Open a web browser and navigate to:

```text
http://localhost:8765
```

## 6. Repository Structure

```text
Paw-Sense/
│
├── index.html
├── server.py
├── build_dashboard.py
├── train_ollama.py
├── Modelfile
├── requirements.txt
├── .gitignore
├── logo.png
├── README.md
└── PROJECT_REPORT.md
```

## 7. Current Limitations

The current implementation has the following limitations:

- Breed identification relies on heuristic image processing and predefined mappings rather than a validated, trained classification model.
- Food analysis uses predefined food profiles and estimation logic.
- Health indicators and telemetry visualizations display simulated values.
- Pet profile information is not maintained through a persistent database.
- Veterinary document uploads do not currently include automated OCR or clinical interpretation.
- The platform is a prototype and is not intended to replace professional veterinary consultation.

## 8. Future Scope

The platform can be extended through the following improvements:

- Integration of persistent database storage for pet profiles and health records.
- Implementation of validated computer-vision models for breed identification and food analysis.
- Integration of OCR technology for veterinary document extraction.
- Connectivity with wearable devices and real-time health-monitoring sensors.
- Improved nutritional analysis and personalized pet-care recommendations.
- Implementation of user authentication and enhanced data management.
- Structured usability testing and performance evaluation.

## 9. Privacy and Responsible Use

Paw Sense uses a locally hosted language model through Ollama for conversational assistance during local execution. This allows AI prompts to be processed within the local environment without requiring third-party cloud inference APIs.

The application is intended for informational and pet-care management purposes. AI-generated responses and estimated nutritional values should not be considered a substitute for professional veterinary advice.
