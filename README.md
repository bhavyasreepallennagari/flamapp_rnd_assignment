📌 Flamapp RnD Assignment
Android (Camera2 + OpenGL ES) + Native C++ (JNI) + Web (TypeScript)
<p align="center"> <img src="https://img.shields.io/badge/Android-Camera2-green?style=for-the-badge" /> <img src="https://img.shields.io/badge/OpenGL-ES_3.0-blue?style=for-the-badge" /> <img src="https://img.shields.io/badge/C++-JNI%20Native-red?style=for-the-badge" /> <img src="https://img.shields.io/badge/Web-TypeScript-yellow?style=for-the-badge" /> </p>
🚀 Overview

This project implements a real-time frame processing pipeline using:

✔ Android Camera2 API
✔ OpenGL ES for GPU rendering
✔ Native C++ (via JNI) for frame processing
✔ Web frontend (TypeScript) for UI + future backend interaction

This assignment demonstrates end-to-end multimedia processing — capturing frames → sending to native C++ → converting → displaying using OpenGL.

✨ Features Implemented
✅ Android (Kotlin)

Camera2 live preview

Real-time frame capture using ImageReader

OpenGL ES rendering pipeline (GLSurfaceView + Renderer)

Texture-based GPU rendering

JNI bridge to native library

Real-time grayscale image processing

✅ Native (C++ via JNI)

Receives NV21 frame buffer

Converts Y-plane to grayscale

Returns processed byte array to Kotlin

Clean modular structure for future filters (Sobel, Canny, Edge Detection)

✅ Web (TypeScript)

Basic UI layout

Fetch API example

Future-ready for backend integration

Clean folder structure

📸 Screenshots
Android App Preview
✔ Live Camera Feed
<img src="https://github.com/user-attachments/assets/1e656da4-6c5b-4bcc-a516-2fd2bd9bbcf9" width="350">
✔ OpenGL Processed Frame
<img src="https://github.com/user-attachments/assets/3bfb9b45-750a-43df-9fac-8a8604754323" width="350">
✔ Real-Time Rendering
<img src="https://github.com/user-attachments/assets/a38b21dc-af16-4288-9573-c96ef55f51c9" width="350">
🧠 Architecture Overview
Camera2 -> ImageReader -> NativeProcessor.kt -> JNI -> native-lib.cpp -> GLRenderer -> Screen

1️⃣ FRAME CAPTURE (Camera2)

Camera2Helper.kt

Opens camera

Creates preview session

Sends frames via ImageReader

2️⃣ JNI BRIDGE

NativeProcessor.kt

Passes frame buffer (ByteArray) to native C++

3️⃣ NATIVE C++ PROCESSING

native-lib.cpp

Converts Y-plane → grayscale buffer

Returns processed array

4️⃣ OPENGL RENDERER

GLRenderer.kt

Uploads texture

Draws on GLSurfaceView using GPU

Shaders from ShaderUtils.kt

🔧 Setup Instructions (IMPORTANT)
1️⃣ Install NDK + CMake

Android Studio → SDK Manager → SDK Tools → check:

✔ NDK

✔ CMake

✔ LLDB

2️⃣ Sync Gradle

The project already contains:

externalNativeBuild {
    cmake {
        path "src/main/cpp/CMakeLists.txt"
    }
}

3️⃣ Build

Connect Android device → Run.

You will see:

Original camera frame

Processed grayscale frame

🗂 Folder Structure
app/
 ├─ java/com/example/flamapp/
 │   ├─ MainActivity.kt
 │   ├─ Camera2Helper.kt
 │   ├─ GLRenderer.kt
 │   ├─ NativeProcessor.kt
 │   └─ ShaderUtils.kt
 ├─ cpp/
 │   ├─ native-lib.cpp
 │   └─ CMakeLists.txt

web/
 ├─ src/index.ts
 ├─ index.html
 └─ package.json

🧩 Key JNI Function (Example)
extern "C"
JNIEXPORT jbyteArray JNICALL
Java_com_example_flamapp_NativeProcessor_nativeProcessFrame(
        JNIEnv* env,
        jobject thiz,
        jbyteArray yBuffer,
        jint width,
        jint height
) {
    jbyte* input = env->GetByteArrayElements(yBuffer, nullptr);
    int size = width * height;

    jbyteArray output = env->NewByteArray(size);
    env->SetByteArrayRegion(output, 0, size, input);

    env->ReleaseByteArrayElements(yBuffer, input, 0);
    return output;
}

🚀 Future Enhancements

Planned extensions (easy to add):

Sobel / Canny edge detection

Color filter pipeline

Face detection using OpenCV

Web backend integration

Upload processed frames to server

UI for switching filters

👩‍💻 Author

Bhavyasree Pallennagari
Flamapp R&D Assignment – 2025
