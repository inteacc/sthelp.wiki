# 📱 Mobile App Documentation  
## GPS Readiness & Login Control

---

## 🔍 Overview

The mobile application enforces **GPS readiness validation before login** to ensure reliable location tracking.

This validation applies **only to the native Android (Capacitor-based) mobile app**, and not to browser-based access.

---

## 🎯 Purpose

This feature ensures that:

- GPS tracking works accurately  
- Location can be captured even when the app is in the background  
- Fake or manipulated GPS data is prevented  
- Compliance with location-based business processes (e.g., attendance, field tracking)  

---

## 🔐 Login Behavior

### 🌐 Web / Browser Login
- Login is **allowed without restrictions**  
- No GPS validation is applied  

---

### 📲 Mobile App (Capacitor / Native Android)

Login is **conditionally allowed**.

The user **cannot log in** unless all GPS readiness checks are satisfied.

---

## 🚫 Login Blocking Conditions

Login will be blocked if **any** of the following conditions are not met:

---

### 1. 📍 Precise Location Permission Not Granted

- The app requires **precise location access**  
- Approximate location is **not sufficient**  

**Reason:**  
Accurate latitude/longitude is required for tracking movement, distance, and location-based activities.

---

### 2. 🔄 Background Location Permission Not Granted

- The app requires **"Allow all the time"** location access  

**Reason:**  
This ensures GPS tracking continues even when:
- the app is minimized  
- the app is running in the background  
- the app is not actively open  

---

### 3. ⚙️ Device Location Services Disabled

- Device-level **Location Services must be ON**  

**Reason:**  
App permissions alone are not enough if the device GPS is turned off.

---

### 4. 🛑 Mock Location Detected

- Login is blocked if **fake GPS / mock location** is detected  

**Reason:**  
Prevents spoofed or manipulated location data.

---

## 💬 User Message

When login is blocked, users will see a message such as:
