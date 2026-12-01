# MEDIGEN — Multimodal Healthcare SaaS Platform

MEDIGEN is a web-based healthcare management platform designed to streamline interactions between patients, doctors, and healthcare administrators. The platform centralizes appointment workflows, patient records, and administrative operations into three dedicated role-based portals, improving accessibility and clinical coordination.

---

## Technologies Used

- **Frontend:** HTML5, CSS3, JavaScript (React / Web Interface)
- **Backend & Database:** Python / Node.js, Supabase / PostgreSQL (or MySQL)
- **AI & Multimodal Features:** AI-assisted symptom/medical data processing
- **Tools & Deployment:** Git, GitHub, VS Code, Vercel

---

## Features

- **Role-Based Dashboards:** Dedicated interfaces and access controls for **Patients**, **Doctors**, and **Administrators**.
- **Patient Module:** Allows patients to register, view medical records, book/manage appointments, and interact with multimodal health tools.
- **Doctor Module:** Enables doctors to review patient profiles, manage consultation schedules, and update clinical notes/prescriptions.
- **Administrator Module:** Provides system-wide oversight to manage users, monitor platform activity, and oversee healthcare records.
- **Responsive Design:** Clean, accessible user interface optimized for desktop and mobile browsers.

---

## Execution Instructions

### Prerequisites
- Modern web browser (Chrome, Edge, or Firefox)
- [Git](https://git-scm.com/) installed on your system
- Node.js (v18+) or Python (3.9+), depending on your local environment setup

### Steps to Run Locally

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/](https://github.com/)<your-username>/<your-medigen-repo>.git
   ```

2. **Navigate to the project directory:**
   ```bash
   cd <your-medigen-repo>
   ```

3. **Install dependencies (if applicable):**
   ```bash
   npm install
   ```
   *(If your project uses static HTML/CSS/JS without a package manager, skip this step.)*

4. **Configure environment variables (if applicable):**
   Create a `.env` file in the root directory and add your database/API keys:
   ```env
   VITE_SUPABASE_URL=your_project_url
   VITE_SUPABASE_ANON_KEY=your_anon_key
   ```

5. **Run the application:**
   ```bash
   npm run dev
   ```
   *(Or open `index.html` directly in your browser / via VS Code Live Server for static builds.)*
