# 🎁 BuyGo – Gift Selling Android Application

**BuyGo** is an Android-based gift-selling application developed by **Yash Tech Solutions**. The application is designed to provide customers with a convenient platform to explore gifts, browse products, and enjoy an easy online shopping experience.

Built using Java and XML, BuyGo integrates Firebase services, PayHere payment integration, and Google Maps to support its shopping experience.

---

## ✨ Features

- **User Authentication** – Firebase-based user authentication.
- **Product Browsing** – Explore available gift products.
- **Product Categories** – Browse products through different categories.
- **Shopping Cart** – Manage selected products before checkout.
- **Online Payments** – PayHere payment gateway integration.
- **Firebase Integration** – Cloud-based application data management.
- **Google Maps Integration** – Location and map-related functionality.
- **User Interface** – Modern Android interface using XML layouts.
- **User-Friendly Navigation** – Easy navigation throughout the application.

---

## 🛠️ Tech Stack

| Technology | Description |
|---|---|
| Java | Primary programming language |
| XML | Android UI development |
| Android Studio | Development environment |
| Material Components | UI components |
| Firebase | Backend services |
| PayHere | Online payment integration |
| Google Maps | Map and location services |
| Gradle | Build automation |

---

## 📦 Application Information

| Property | Details |
|---|---|
| Application Name | BuyGo |
| Developer | Yash Tech Solutions |
| Package Name | `lk.jiat.buygo` |
| Platform | Android |
| Programming Language | Java |
| UI Design | XML |
| Backend | Firebase |
| Payment Gateway | PayHere |
| Maps Integration | Google Maps |

---

## 📂 Project Structure

```text
BuyGo/
│
├── app/
│   ├── src/
│   │   └── main/
│   │       ├── java/
│   │       │   └── lk/jiat/buygo/
│   │       │
│   │       ├── res/
│   │       │   ├── drawable/
│   │       │   ├── layout/
│   │       │   ├── mipmap/
│   │       │   ├── values/
│   │       │   └── menu/
│   │       │
│   │       └── AndroidManifest.xml
│   │
│   └── google-services.json
│
├── build.gradle
├── settings.gradle
├── gradle/
├── gradlew
├── gradlew.bat
└── README.md
```

---

## ⚙️ Prerequisites

Before running BuyGo, ensure that you have:

- Android Studio
- Java Development Kit (JDK)
- Android SDK
- Firebase account
- Android emulator or physical Android device
- Internet connection

---

## 🚀 Getting Started

### Step 1 – Clone the Repository

```bash
git clone <your-repository-url>
```

Navigate to the project directory:

```bash
cd BuyGo
```

### Step 2 – Open the Project

Open the project using Android Studio.

### Step 3 – Configure Firebase

1. Open the [Firebase Console](https://console.firebase.google.com/).
2. Create or select a Firebase project.
3. Register the Android application using:

```text
lk.jiat.buygo
```

4. Download the `google-services.json` configuration file.
5. Place it inside the `app/` directory.
6. Enable the Firebase services required by the application.

### Step 4 – Configure PayHere

Configure the PayHere payment gateway using your merchant credentials.

Use sandbox credentials for development and testing.

For production, sensitive payment initialization and verification should be handled through a trusted backend server.

### Step 5 – Configure Google Maps

1. Create a Google Maps API key through Google Cloud Console.
2. Enable the required Maps APIs.
3. Configure the API key according to the Android application setup.
4. Restrict the key to the appropriate Android application.

### Step 6 – Run the Application

1. Wait for Gradle synchronization.
2. Connect an Android device or launch an emulator.
3. Select the application run configuration.
4. Click **Run** in Android Studio.

---

## 🏗️ Build the Application

Build the debug APK using Gradle.

**Windows**

```powershell
.\gradlew.bat assembleDebug
```

**macOS / Linux**

```bash
./gradlew assembleDebug
```

### APK Output Location

```text
app/build/outputs/apk/debug/app-debug.apk
```

---

## 🔐 Security Considerations

- Protect Firebase configuration and backend resources using appropriate security rules.
- Never expose private merchant credentials in the Android source code.
- Validate payment transactions through a trusted backend.
- Restrict Google Maps API keys.
- Validate user input and network requests.
- Use HTTPS for production communication.

---

## 📄 License

No license file is currently included in this project. Add an appropriate license before distributing the application publicly.

---

## 👨‍💻 Developer

**Yash Tech Solutions**

**Project:** BuyGo – Gift Selling Android Application

**Package Name:** `lk.jiat.buygo`

---

⭐ If you find this project useful, consider giving it a star on GitHub!
