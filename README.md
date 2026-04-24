# Smart Campus Canteen Automation System 🍽️

A real-time Android application built to bridge the communication gap between the canteen billing counter and the kitchen staff. This system digitizes the traditional token system and provides live inventory tracking.

## 🚀 Key Features
* **Real-Time Kitchen Sync:** Menu availability (Available/Sold Out) updates instantly across all devices using Firebase Realtime Database.
* **Concurrent-Safe Token Generation:** Firebase Transactions guarantee unique order tokens even during peak rush hours.
* **Live Order Tracking:** 3-step live tracker for students (Received ➔ Preparing ➔ Ready).
* **Role-Based Access Control:** Google Sign-In for students and secure password-protected access for Kitchen and Counter staff.
* **Offline Persistence:** App continues to function without internet and auto-syncs data immediately upon reconnection.

## 🛠️ Technology Stack
* **Language:** Java
* **IDE:** Android Studio
* **Backend:** Firebase (Realtime Database & Authentication)
* **UI Components:** RecyclerView, CardView (Zomato-style UI)

## 👥 Team Members
* Yash Dalavi
* Yashvardhan Jangid
* Shubham Dheple
* Harshada Gujar

## ⚙️ How to Run Locally
1. Clone this repository using `git clone`.
2. Open the project in Android Studio.
3. Let Gradle sync completely.
4. Run the application on an Android Emulator (API 24+) or a physical device.
