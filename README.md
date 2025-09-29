Dankook University, 3rd Year 1st Semester (Spring 2025)

## LawMate: AI-Powered Legal Document Analysis and Consultation Platform

LawMate is a legal support platform that combines an AI-powered legal consultation chatbot with a legal document risk analysis feature. It helps users easily and quickly resolve legal issues by providing intelligent analysis of their legal problems and offering guidance on legal documents.

This project addresses the challenges of traditional legal services, such as high costs, limited accessibility for the general public, and the difficulty of understanding legal jargon and documents.

---

### Project Overview

| Category | Description |
| :--- | :--- |
| **Problem Statement** | Individuals often struggle to analyze and understand complex legal documents on their own, which can lead to legal harm from unfair contracts. |
| **Solution** | We provide an automated, AI-powered legal document analysis and consultation service, enabling anyone to manage legal risks and receive necessary legal support at a low cost. |
| **Key Goals** | • AI-based automated analysis and risk extraction from legal documents<br>• Chatbot support for conversational legal queries<br>• User-friendly document management features<br>• Conversion of analysis reports to PDF for download |

---

### Key Features

| Feature | Description |
| :--- | :--- |
| **AI Legal Consultation Chatbot** | An AI analyzes the user's legal problems from natural language input and suggests appropriate legal courses of action. |
| **Legal Document Risk Analysis** | The AI analyzes documents (e.g., contracts, complaints) uploaded by the user to detect missing or unfavorable clauses and suggests improvements. |
| **Customized User Support** | A dedicated page for managing a user's document history, analysis results, and chatbot conversations. |
| **PDF Conversion and Storage** | Allows users to convert analyzed reports and corrected documents into PDF files for easy storage and sharing. |

---

### Technology Stack

| Category | Technology | Description |
| :--- | :--- | :--- |
| **AI / NLP** | `KoBERT`, `KR-BERT-MEDIUM`, `GPT-3.5 API` | For analyzing Korean legal documents and implementing the AI chatbot. |
| **OCR** | `Tesseract OCR`, `EasyOCR` | Used to extract text from image and PDF documents. |
| **Frontend** | `React`, `Flutter` | For developing the web and mobile (Android/iOS) applications. |
| **Backend** | `FastAPI` | To build the API server that connects the AI models and the frontend. |
| **Database** | `PostgreSQL` | For storing and managing user data, analysis results, and consultation history. |
| **Deployment** | `Docker`, `AWS/GCP` | For setting up the service's deployment and operational environment. |

---

### Repository Structure

| File/Directory | Description |
| :--- | :--- |
| **LawMate/** | The main project directory. |
| ├── **backend/** | The FastAPI-based API server and AI model integration code. |
| │   ├── `models/` | AI model training and inference code. |
| │   ├── `api/` | Defines and implements the API endpoints. |
| │   ├── `database/` | Files for database connection and management. |
| │   └── `requirements.txt` | Python dependency file. |
| ├── **frontend/** | The source code for the web and mobile applications. |
| │   ├── **web/** | The source code for the React-based web app. |
| │   │   ├── `src/` | React components, pages, stylesheets, etc. |
| │   │   └── `package.json` | Web frontend dependency file. |
| │   └── **mobile/** | The source code for the Flutter-based mobile app. |
| │       ├── `lib/` | Dart source code and widgets. |
| │       └── `pubspec.yaml` | Flutter dependency file. |
| ├── **docs/** | Project plans, presentation materials, API documentation, etc. |
| └── `README.md` | This file, providing an overview of the project. |

---

### Development Timeline

| Week | Task |
| :--- | :--- |
| **Week 1-2** | Project planning, tech stack selection, and data collection. |
| **Week 3-4** | AI model training and initial testing. |
| **Week 5-6** | Development of the legal consultation chatbot and legal document templates. |
| **Week 7-8** | Development of OCR and document analysis features. |
| **Week 9-10** | Implementation of contract risk analysis and clause suggestion features. |
| **Week 11-12** | Development of the mobile and web frontend. |
| **Week 13-14** | Integrated system testing and UI/UX improvements. |
| **Week 15** | Final review and project presentation. |

---

### Team Members and Roles

* **Kim Tae-gyeong:** Frontend Development, Data Preprocessing and Analysis
* **Park Yu-bin:** Backend Development, API Design and Implementation
* **Jeon Hye-rim:** AI Model Development and Integration, OCR and Contract Analysis

---

### Future Directions

* **Advanced AI Legal Consultation:** Enhance accuracy by continuously training the NLP model with new legal precedents and laws. Introduce voice-based consultation for improved user experience.
* **Expanded Document Generation:** Add a wider variety of legal document templates and multilingual support for international business use.
* **Enhanced Contract Risk Assessment:** Implement a scoring system for legal risks and add features for automatic clause suggestions and document comparison.
* **Collaboration with Businesses:** Offer an AI-powered legal analysis API and SaaS for businesses and law firms to improve their efficiency.