# 🍳 Recipe Discovery Application

**Recipe Discovery App** is a beautifully designed, cross-platform mobile application built with Flutter. It serves as a digital cookbook, allowing users to seamlessly browse, discover, and view detailed instructions for a wide variety of delicious meals. The app integrates with a remote REST API to fetch real-time culinary data, presenting it through a clean, highly visual user interface.

## ✨ Key Features

* **Dynamic Recipe Feed:** Automatically fetches and displays a curated list of meals from an external culinary API, ensuring users always have fresh ideas for their next meal.
* **Comprehensive Recipe Details:** Provides a dedicated detail view for each dish, breaking down the required ingredients, measurements, and step-by-step preparation instructions.
* **Custom UI & Animations:** Features engaging visual elements, including an introductory splash screen and custom-painted background patterns (`CustomPainter`) to enhance the aesthetic appeal of the recipe cards.
* **Robust Data Modeling:** Utilizes strongly typed Dart models to parse complex JSON responses from the API into structured, predictable data objects for the UI.

## 🏗️ System Architecture

* **Frontend Framework:** Developed entirely in Flutter, allowing the application to compile natively for Android, iOS, Web, and Desktop environments from a single codebase.
* **Service Layer:** A dedicated API service abstraction (`api_services.dart`) isolates network communication and HTTP requests from the presentation layer, adhering to clean architecture principles.
* **Component-Driven UI:** The user interface is broken down into reusable widgets (e.g., `recipe_pattern.dart`) to ensure maintainability and a consistent design language across the app.

## 🛠️ Tech Stack

* **Framework:** Flutter & Dart
* **Networking:** Standard Dart HTTP protocols for RESTful API consumption
* **UI/UX:** Native Flutter widgets, CustomPainters for dynamic rendering, and local asset management for high-quality food imagery.

## 🚀 Getting Started

### Prerequisites
* Flutter SDK (Latest stable version)
* Dart SDK
* An active internet connection (to fetch API data)

### Installation & Execution

1.  **Clone the repository:**
    ```bash
    git clone [https://github.com/ajee139/recipe_app.git](https://github.com/ajee139/recipe_app.git)
    cd recipe_app
    ```

2.  **Install dependencies:**
    ```bash
    flutter pub get
    ```

3.  **Run the application:**
    Connect a physical device or start a simulator, then run:
    ```bash
    flutter run
    ```

---
## 👨‍💻 About the Developer
Engineered by **Ajijolaoluwa Adesoji**, Full-Stack & AI Engineer. This application highlights proficiency in building data-driven mobile applications with Flutter, demonstrating a strong grasp of asynchronous programming, REST API integration, and custom UI rendering techniques.
