# UniVerse: Technical Interview Preparation Guide

This document provides a deep dive into the architecture, technology choices, and implementation details of UniVerse. Use this to prepare for technical interviews.

---

## 1. High-Level Architecture
**Question: "Can you explain the overall architecture of your application?"**

*   **Framework:** Built with **Next.js 14+** using the **App Router**. This allows for a hybrid approach:
    *   **Server Components (RSC):** Used for rendering static content and fetching data securely on the server, reducing the JavaScript bundle size on the client.
    *   **Client Components:** Used for interactive elements like the AI Chatbot, 3D Carousel, and forms.
*   **Frontend-as-a-Service (BaaS):** Leverages **Firebase** for the backend (Auth, Database, Storage), which allowed me to focus on the user experience and AI integration rather than managing infrastructure.
*   **AI Integration:** Uses **Firebase Genkit** to orchestrate LLM flows, providing structured data and improved content generation.

## 2. Authentication & User Management
**Question: "How did you handle user authentication and authorization?"**

*   **Implementation:** Used **Firebase Authentication**.
*   **Flow:**
    1.  Users sign up/in via `src/actions/email-auth.ts`.
    2.  An **AuthContext** (`src/context/auth-context.tsx`) manages the global authentication state using the `onAuthStateChanged` listener.
    3.  **Persistence:** Handled automatically by Firebase (using cookies/indexedDB) so users stay logged in across refreshes.
*   **Authorization:** In a production setting, I used **Firestore Security Rules** to ensure users can only modify their own events. For the demo, I kept permissions open to showcase the flow, but implemented server-side checks in **Server Actions** (`src/actions/crud-events.ts`) to demonstrate best practices.

## 3. The AI Layer (Genkit & Gemini)
**Question: "How did you implement AI, and what specific problems did it solve?"**

*   **Technology:** **Firebase Genkit** + **Google Gemini 2.0 Flash**.
*   **Features:**
    1.  **Conversational Discovery:** The `generateEventParametersFlow` takes a natural language query and converts it into structured JSON filters (category, date, location). This solves the "cold start" problem where users don't know what to search for.
    2.  **Content Optimization:** The `improveDescriptionFlow` uses AI to proofread and simplify event descriptions, ensuring a consistent tone across the platform.
*   **Technical Implementation:** Used **Zod** for schema validation. By defining an `outputSchema`, I forced the LLM to return valid JSON, which the frontend uses to update the UI state immediately without manual parsing.

## 4. Data Management (Firestore & Storage)
**Question: "How is your data structured and stored?"**

*   **Database:** **Cloud Firestore** (NoSQL).
    *   **`events` collection:** Stores event metadata.
    *   **`registrations` collection:** Stores user-to-event mappings.
*   **Storage:** **Firebase Cloud Storage** for high-resolution event images.
*   **Optimization:** 
    *   **Server Actions:** Used Next.js Server Actions for all CRUD operations to keep database logic off the client.
    *   **Image Compression:** Implemented `browser-image-compression` on the client to reduce upload times and storage costs before sending images to Firebase Storage.

## 5. UI/UX & Animations
**Question: "Tell me about your approach to the frontend and animations."**

*   **Styling:** **Tailwind CSS** for responsive, utility-first design.
*   **Component Library:** **ShadCN UI** for high-quality, accessible components.
*   **Animations:** 
    *   **Framer Motion:** Used for the 3D Event Carousel and the "Waving Lines" background grid.
    *   **Interactive Background:** The grid responds to mouse coordinates using CSS variables and a custom React hook for performance, ensuring the main thread isn't blocked by constant re-renders.

## 6. Hosting & Deployment
**Question: "How is the app hosted and what is the CI/CD pipeline?"**

*   **Platform:** **Firebase App Hosting**.
*   **Benefits:** It's Next.js-aware, meaning it automatically handles the deployment of Server Components and Server Actions. It integrates directly with GitHub, providing a preview URL for every pull request.

## 7. Challenges & Solutions
**Question: "What was a major technical challenge you faced?"**

*   **Challenge:** **Hydration Mismatches.** Using `Math.random()` or `window` objects for the background grid caused errors because the server-rendered HTML didn't match the client.
*   **Solution:** I deferred the execution of these browser-specific calculations to a `useEffect` hook, ensuring they only run once the component has successfully mounted on the client.

---

### Pro-Tip for the Interview:
When they ask "Why did you use Genkit?", mention that it provides **traceability** and **observability**. It makes AI calls predictable by using Zod schemas for structured output, which is much more reliable than raw string parsing.