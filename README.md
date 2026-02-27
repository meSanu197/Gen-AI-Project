#  AI-Based Code Documentation Generator

A Flask-based web application that automatically generates professional technical documentation from source code using Meta LLaMA 3 (70B) via the Hugging Face Inference API.

This system analyzes user-provided source code and produces structured technical documentation, which can also be exported as a professionally formatted PDF.

 📌 Project Overview

Software documentation is often neglected due to time constraints. This project automates the documentation process using a Large Language Model (LLM).

The application:
 Accepts source code input from users
 Sends structured prompts to Meta-Llama-3-70B-Instruct
 Generates formal technical documentation
 Allows users to download the documentation as a PDF file

The system ensures consistency, clarity, and professional formatting.

---

# System Architecture
Frontend (HTML/CSS/JS)
↓
Flask Backend Server
↓
Hugging Face Inference API
↓
Meta-Llama-3-70B-Instruct Model
↓
Generated Technical Documentation
↓
PDF Generation using FPDF


---
⚙️ Core Functionalities

 1️⃣ AI-Based Documentation Generation

 Uses "InferenceClient" from "huggingface_hub"
 Model: "meta-llama/Meta-Llama-3-70B-Instruct"
 Structured prompt design ensures output includes:

  - SYSTEM OVERVIEW  
  - COMPONENT ARCHITECTURE  
  - DETAILED LOGIC FLOW  
  - PARAMETER DEFINITIONS  

---

### 2️⃣ Secure API Key Management

- Uses "python-dotenv"
- Hugging Face token is stored in `.env`
- Prevents exposure of secrets in source code


3️⃣ Professional PDF Generation

- Custom `PDF` class extends `FPDF`
- Adds:
  - Header: "Technical Specification Document"
  - Footer with dynamic page numbers
- Auto-detects section headers and formats them in bold
- Handles encoding compatibility (Latin-1)
- Generates downloadable PDF using `send_file`

---

4️⃣ Error Handling

- Handles:
  - Missing input validation
  - API failures (401, 503, etc.)
  - PDF generation errors
- Logs detailed errors in terminal for debugging

---

 🛠️ Technologies Used

| Category | Technology |
|----------|------------|
| Backend | Flask |
| AI Model | Meta-Llama-3-70B-Instruct |
| AI API | Hugging Face Inference API |
| PDF Generation | FPDF |
| Environment Config | python-dotenv |
| Language | Python |

### ✅ Conclusion

This project showcases how Generative AI can streamline the software documentation process by automatically transforming source code into structured technical documentation. By integrating a Flask backend with a large language model through the Hugging Face API, the system delivers clear, consistent, and professional outputs. The addition of PDF generation enhances usability for academic and professional submissions. Overall, the solution improves productivity, reduces manual effort, and supports better software maintainability.

