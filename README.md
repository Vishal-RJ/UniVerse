# UniVerse - College Event Discovery Platform

UniVerse is a modern, responsive web application built with Next.js and Firebase, designed to help college students discover and register for campus events. It features an AI-powered chatbot and an intelligent event description optimizer.

## 🚀 Features

- **Event Discovery:** Browse upcoming and past college events with high-performance rendering.
- **AI Assistant:** A built-in chatbot that translates natural language queries into complex event filters.
- **Event Management:** A dedicated dashboard for organizers to create, manage, and track event registrations.
- **Intelligent Proofreading:** AI-powered description improvement to ensure professional event listings.
- **Responsive Design:** Fully optimized for mobile, tablet, and desktop views.

## 🛠 Tech Stack

- **Frontend:** Next.js 15 (App Router), React, Tailwind CSS, ShadCN UI
- **Backend:** Firebase (Authentication, Firestore, Cloud Storage)
- **AI Layer:** Google Gemini via Firebase Genkit
- **Animations:** Framer Motion

## 📦 Getting Started

### Prerequisites

- Node.js 18+
- A Firebase Project

### Installation

1. Clone the repository:
   ```bash
   git clone https://github.com/your-username/universe-events.git
   cd universe-events
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Set up environment variables:
   Create a `.env` file in the root directory and add your Firebase and Google AI credentials:
   ```env
   NEXT_PUBLIC_FIREBASE_API_KEY=your_api_key
   NEXT_PUBLIC_FIREBASE_AUTH_DOMAIN=your_project.firebaseapp.com
   NEXT_PUBLIC_FIREBASE_PROJECT_ID=your_project_id
   NEXT_PUBLIC_FIREBASE_STORAGE_BUCKET=your_project.appspot.com
   NEXT_PUBLIC_FIREBASE_MESSAGING_SENDER_ID=your_id
   NEXT_PUBLIC_FIREBASE_APP_ID=your_app_id
   GOOGLE_API_KEY=your_gemini_api_key
   ```

4. Run the development server:
   ```bash
   npm run dev
   ```

## 📤 How to Push to GitHub

1. **Create a new repository** on GitHub.
2. Open your terminal in this project folder and run:

   ```bash
   # Initialize Git
   git init

   # Add all files (Note: .gitignore will protect your .env)
   git add .

   # Commit changes
   git commit -m "Initial commit: UniVerse platform complete"

   # Rename branch and link to remote
   git branch -M main
   git remote add origin https://github.com/your-username/universe-events.git

   # Push to GitHub
   git push -u origin main
   ```

## 📄 License

This project is open-source and available under the MIT License.
