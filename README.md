# 📚 ISKCON Library Portal

> A spiritual digital library platform built to make ISKCON’s literature easily accessible to devotees worldwide — combining translation automation, cloud integration, and community service.

----------------
##Overview

The **ISKCON Library Portal** is a web-based platform designed to host and display ISKCON’s spiritual books, lectures, and resources.  
It allows users to:
- Read ISKCON books online (uploaded via Google Drive or Firebase Storage)
- Instantly translate pages into other languages using APIs
- Access categorized literature in multiple languages
- Manage content easily through an admin dashboard

This project was created as part of the **Service Learning Course** at **Symbiosis Institute of Technology, Pune**, in collaboration with **ISKCON NVCC Pune**.  
Our goal was to digitize spiritual literature while using technology to make it more inclusive and accessible.


## 🧭 Features

✅ **Book Upload & Management**
- Admins can upload PDFs to Firebase Storage or link via Google Drive.

✅ **Live PDF Viewer**
- Embedded PDF viewer with smooth reading experience.

✅ **Smart Translation**
- Integrated with **MyMemory** and **LibreTranslate APIs** to instantly translate text.

✅ **Search & Filter**
- Search by book name, author, language, or category.

✅ **Admin Dashboard**
- Secure login for uploading, editing, or deleting content.

✅ **Responsive UI**
- Built with modern, mobile-friendly design using Tailwind CSS.

✅ **Community Focus**
- Designed to support ISKCON’s goal of sharing spiritual knowledge freely.

---

## 🧠 Tech Stack

**Frontend**   | React + Vite |
**Styling**    | Tailwind CSS + PostCSS + Autoprefixer |
**Backend / Database**   | Firebase Firestore |
**Storage**   | Firebase Storage / Google Drive Links |
**Authentication**   | Firebase Auth |
**APIs Used**   | MyMemory API, LibreTranslate API |
**Icons / UI Library**   | Lucide React, ShadCN UI |
**Deployment**   | Firebase Hosting / Vercel |

---

## ⚙️ Setup Instructions

### 1️⃣ Clone the repository
git clone https://github.com/<your-username>/iskcon-library-portal.git
cd iskcon-library-portal

2️⃣Install dependencies --> npm install

3️⃣ Configure Firebase --
   --VITE_FIREBASE_API_KEY=your_api_key
   --VITE_FIREBASE_AUTH_DOMAIN=your_auth_domain
   --VITE_FIREBASE_PROJECT_ID=your_project_id
   --VITE_FIREBASE_STORAGE_BUCKET=your_storage_bucket
   --VITE_FIREBASE_MESSAGING_SENDER_ID=your_sender_id
   --VITE_FIREBASE_APP_ID=your_app_id
   
4️⃣ Run the app locally --> npm run dev

5️⃣ Build for production --> npm run build

🌍 Project Structure
iskcon-library-portal/
├── client/
│   ├── src/
│   │   ├── components/
│   │   ├── pages/
│   │   │   ├── Library.tsx
│   │   │   ├── AdminLibrary.tsx
│   │   ├── hooks/
│   │   ├── lib/
│   │   ├── App.tsx
│   │   └── main.tsx
│   ├── public/
│   └── index.html
├── package.json
├── tailwind.config.ts
├── postcss.config.js
└── README.md

📖 API Integration (Translation)
The system uses two APIs for translation:

**MyMemory Translation API
     https://api.mymemory.translated.net/get?q=Hello World!&langpair=en|ne
**LibreTranslate API
     POST https://libretranslate.com/translate
{
  "q": "Hello world",
  "source": "en",
  "target": "ne"
}
💫 Screenshots
<img width="1383" height="647" alt="image" src="https://github.com/user-attachments/assets/154acd87-41bf-47c7-b6d1-0747785d8487" />
<img width="1383" height="647" alt="image" src="https://github.com/user-attachments/assets/3157c2f7-d174-404e-a8cf-b80e5082eaed" />
<img width="1383" height="647" alt="image" src="https://github.com/user-attachments/assets/fd2e6765-3904-41e4-845a-ce0492bb8ed7" />
<img width="1383" height="647" alt="image" src="https://github.com/user-attachments/assets/3b97e1b9-b309-4c0e-9c15-b4e366d95ca9" />
<img width="1383" height="647" alt="image" src="https://github.com/user-attachments/assets/9f7820df-8ace-4125-9db3-d6f2985edc54" />
<img width="1383" height="647" alt="image" src="https://github.com/user-attachments/assets/5e676aa1-47cf-40af-888f-50e73343e013" />



🧾 Future Scope
--Add user login for personalized reading lists
--Enable multi-language translation UI toggle
--Integrate audiobook & video sections
--Add progress tracking for readers
--Deploy as a Progressive Web App (PWA)
