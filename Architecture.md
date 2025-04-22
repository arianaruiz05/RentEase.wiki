# Purpose: 
This section outlines the structural blueprint of the RentEase application, detailing how the frontend and backend components interact to deliver core functionalities like housing listings, secure messaging, and AI-driven roommate matching. The goal is to help developers understand the system layout and dependencies for easier onboarding, debugging, and future development.

# Architecture Diagram. 
Visual representation of the system architecture, showing the interaction between different components.

# Frontend Architecture. 
The frontend is built using FlutterFlow, which compiles to Flutter (Dart). It’s a low-code/no-code visual development environment that supports full UI logic integration and Firebase connectivity.

**Key components include:**
- Authentication pages (Sign Up / Login for both students and landlords)
- Home dashboard with tab navigation: Listings, Roommates, Messages, Profile
- Dynamic UI Pages: Listing details, Roommate matches, Chat interface
- Cloud Function triggers (for tasks like roommate matching and analytics logging)
- In-app state management using FlutterFlow's built-in state system
- Firebase Analytics integration for retention, engagement, and behavior tracking

# Backend Architecture.  
RentEase uses Firebase as a serverless backend to streamline development and scale effortlessly.

## Core backend services:

**Firebase Authentication**
- Handles user registration and login (separate flows for students and landlords).

**Cloud Firestore**
- Stores user profiles, onboarding preferences, listings, roommate match data, and chat history.
- Uses structured collections like users, listings, messages, and suggested_roommates.

**Firebase Cloud Functions**
- Custom backend logic, e.g., roommate matching based on onboarding data using scoring logic.
- Also used to handle post-processing of data, future notifications, or scalable business logic.

**Firebase Storage**
- Stores user-uploaded images such as profile pictures and listing photos.

**Firebase Analytics & Crashlytics:**
- Tracks key metrics like DAU/MAU, 7-day retention, crash logs, and feature usage.