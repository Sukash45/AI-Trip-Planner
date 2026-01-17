# 🌍 AI Smart Travel Planner

An intelligent travel planning application that generates personalized itineraries using **Google Gemini AI**. This full-stack app integrates **Google Maps** for location data and **Firebase** for secure user authentication and data storage.

## 🎥 Project Demo
*(Paste your GIF or Video link here. Example: ![Demo](link-to-gif))*
> *Note: This project is designed to run locally to ensure data privacy and manage API usage limits.*

## 🚀 Key Features
* **AI-Generated Itineraries:** Creates day-by-day travel plans with hotels and places to visit based on budget and travelers.
* **Smart Location Search:** Integrated with **Google Places API** for accurate location data and photo fetching.
* **Secure Authentication:** Google OAuth sign-in powered by **Firebase Auth**.
* **Responsive UI:** Built with **Tailwind CSS** for a seamless mobile and desktop experience.

## 💻 Tech Stack
* **Frontend:** React.js, Vite, Tailwind CSS, Shadcn/UI
* **Backend & Services:** Firebase (Firestore & Auth), Google Gemini AI
* **APIs:** Google Places API, Gemini Generative AI SDK

## ⚙️ How to Run Locally

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/Sukash45/AI-Trip-Planner.git](https://github.com/Sukash45/AI-Trip-Planner.git)
    ```

2.  **Install dependencies:**
    ```bash
    cd AI-Trip-Planner
    npm install
    ```

3.  **Set up Environment Variables:**
    Create a `.env.local` file and add your API keys:
    ```env
    VITE_GOOGLE_PLACE_API_KEY=your_key
    VITE_GEMINI_API_KEY=your_key
    VITE_GOOGLE_AUTH_CLIENT_ID=your_client_id
    # Add Firebase config keys here
    ```

4.  **Run the App:**
    ```bash
    npm run dev
    ```
