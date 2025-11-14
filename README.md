Here is a **clean, perfect, interview-ready README.md**, with all your uploaded images properly embedded.
Just **copy-paste this entire block into your README.md on GitHub** — nothing else.

---

# 🔥 **Flamapp RnD Assignment (Android + Native C++ + Web)**

### **Bhavyasree Pallennagari — 2025**

---

# 🚀 Features Implemented

## ✅ **Android (Kotlin + Camera2 + OpenGL)**

* Live Camera2 preview
* Real-time frame processing pipeline
* GPU-accelerated OpenGL rendering
* Two-pane preview (Original + Processed)
* JNI bridge to native C++
* Grayscale frame processing
* Real device support and tested on Android 13

---

## ✅ **Native Layer (C++ / NDK)**

* JNI bridge implementation
* Receives RGBA frame from Android
* Converts to grayscale
* Returns processed buffer back to Kotlin
* Framework ready for edge-detection: Sobel / Canny

---

## ✅ **Web (TypeScript)**

* Simple UI
* Fetch API sample
* Can be extended to interact with a backend
* Clean project structure

---

# 📸 **Screenshots (Captured from My Device)**

### **Original frame (Camera2 Preview)**

<img src="https://github.com/user-attachments/assets/1e656da4-6c5b-4bcc-a516-2fd2bd9bbcf9" width="350"/>

<img src="https://github.com/user-attachments/assets/a38b21dc-af16-4288-9573-c96ef55f51c9" width="350"/>

---

### **Processed frame (Grayscale Output from C++ Layer)**

<img src="https://github.com/user-attachments/assets/3bfb9b45-750a-43df-9fac-8a8604754323" width="350"/>

<img src="https://github.com/user-attachments/assets/15eb53c6-47ad-419e-a066-c5ba6c8a7ba8" width="350"/>

---

# 🏗 **Architecture Overview**

```
Android Camera2  →  Camera2Helper.kt
                →  GLRenderer.kt (OpenGL Texture)
                →  NativeProcessor.kt (JNI)
                →  native-lib.cpp (C++)
                →  Processed Grayscale Frame
                →  Rendered on GLSurfaceView
```

### **Flow Summary**

1. Camera frame captured (YUV → RGBA)
2. Sent to native (JNI)
3. C++ converts to grayscale
4. Returned to Kotlin
5. Displayed using OpenGL Surface

---

# 🛠 **Setup Instructions**

## 1️⃣ **Install NDK & CMake**

Android Studio → SDK Manager → SDK Tools → check:

* ✔ NDK
* ✔ CMake
* ✔ LLDB

---

## 2️⃣ **Gradle Build**

CMake integrated via:

```gradle
externalNativeBuild {
    cmake {
        path "src/main/cpp/CMakeLists.txt"
    }
}
```

---

## 3️⃣ **Run on Device**

* Connect Android phone
* Click **Run**
* App will show:

  * Original Camera Preview
  * C++ Processed Frame (Grayscale)

---

# 📂 **Folder Structure**

```
app/
 ├─ java/com/example/flamapp/
 │   ├─ MainActivity.kt
 │   ├─ Camera2Helper.kt
 │   ├─ GLRenderer.kt
 │   ├─ NativeProcessor.kt
 │   └─ ShaderUtils.kt
 ├─ cpp/
 │   ├─ CMakeLists.txt
 │   └─ native-lib.cpp

web/
 ├─ src/index.ts
 ├─ index.html
 └─ package.json
```

---

# 👩‍💻 **Author**

**Bhavyasree Pallennagari**
*Flamapp R&D Assignment – 2025*
