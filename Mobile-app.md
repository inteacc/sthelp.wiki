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


# Mobile Location Tracking README

This document is the shared working reference for mobile device registration,
live location tracking, status rules, and future collaboration on this area.

## Current Baseline

- Baseline name: Mobile location tracking 1.0
- Baseline meaning: mobile device registration works and can be committed before
  larger tracking/status changes are added.
- Android app version: `versionName "1.0"` and `versionCode 1` in
  `android/app/build.gradle`.

## Main Components

- Android foreground service:
  `android/app/src/main/java/com/inteaccst/app/LocationSyncService.java`
- Capacitor plugin bridge:
  `android/app/src/main/java/com/inteaccst/app/LocationSyncPlugin.java`
- Frontend GPS bootstrap:
  `src/main/frontend/gps/gps-bootstrap.ts`
- Mobile GPS REST controller:
  `src/main/java/com/inteacc/st/rest/gps/InteaccMobileGpsController.java`
- GPS business service:
  `src/main/java/com/inteacc/st/service/InteaccGpsServiceBean.java`
- Live map data service:
  `src/main/java/com/inteacc/st/service/InteaccGpsDeviceLocationServiceBean.java`
- Live map view:
  `src/main/java/com/inteacc/st/view/devicelivemap/DeviceLiveMapView.java`
- Live map JavaScript:
  `src/main/frontend/js/device-live-map.js`

## Login And Status Concepts

- Mobile login/registration is represented by
  `MobileDevice.mobileApiTokenIssuedAt`.
- "Logged in today" means `mobileApiTokenIssuedAt` falls on the current server
  local date.
- Latest GPS/status update time is represented on the map row by
  `DeviceLocationLast.capturedAt`.
- Movement status is based on `DeviceLocationLast.lastMovementAt`.
- Manual logout/offline is represented by `DeviceLocationLast.liveStatus =
  OFFLINE`.

Do not use last GPS captured time as proof that the user logged in today. A user
can have old GPS data from a previous day.

## Dashboard Count Rules

The live map dashboard should separate these cases:

- `Online`: logged in today, latest request has not failed, last update is
  within the online window, and live status is `ACTIVE`.
- `Logged in offline`: logged in today, but current status is offline, failed,
  or older than the online window.
- `Inactive > configured inactive window`: logged in today and either status is
  `IDLE`, latest request failed after the last location, or the update age is
  above `GpsConfig.liveMapInactiveMinutes`.
- `Has not logged in today`: not logged in today based on
  `mobileApiTokenIssuedAt`.
- `Total`: all rows returned to the live map after the active-only filter.

The inactive dashboard label must be built from
`GpsConfig.liveMapInactiveMinutes`; do not hardcode "1 hour" in the UI.

## Screen-Off Rule

A user who remains logged in should not become Offline just because the Android
screen is turned off.

The intended design is:

- The Android foreground service continues running after login.
- It sends a lightweight status heartbeat even if a fresh GPS fix is not
  available.
- It separately tries to send a full location heartbeat when GPS is available.
- The server can update `DeviceLocationLast.capturedAt` from the status
  heartbeat so the map knows the device is still connected.
- Movement and Idle/Active are still based on movement time, not screen state.

## Map Pin Rules

- Active/Online pin: deep green Leaflet marker image (`green`).
- Idle pin: yellow/gold Leaflet marker image (`gold`).
- Offline or failed pin: red Leaflet marker image (`red`).
- Do not use `brightgreen` unless the referenced marker asset is confirmed to
  exist. A missing marker asset can make the pin look broken.
- Do not reduce opacity for Offline pins. Reduced opacity makes some Offline
  devices look light red while others look deep red.

## Collaboration Rules

- Before a major change, commit or tag the working baseline first.
- If the user asks to roll back, roll back only the latest assistant changes and
  preserve unrelated worktree changes.
- Keep mobile tracking changes scoped to the files listed in this document when
  possible.
- When changing status definitions, update this README in the same change.
- When changing dashboard counts, update both the button text and drilldown
  filter logic.
- When adding a new status field to the map row, update:
  `DeviceLiveLocationRow`,
  `InteaccGpsDeviceLocationServiceBean`, and any drilldown view that should show
  the value.

## Verification

Server compile:

```bash
sh ./gradlew compileJava
```

Android compile:

```bash
cd android
./gradlew :app:compileDebugJavaWithJavac
```

Known environment note:

- If Android compile fails with `error: invalid source release: 21`, the shell is
  running an older JDK. Use JDK 21 for the Android Gradle build.

## Manual Test Checklist

- Login from a mobile device and confirm registration succeeds.
- Confirm the device appears on the live map.
- Turn the screen off while staying logged in.
- Wait longer than one refresh cycle and confirm the device does not become
  Offline only because the screen is off.
- Logout and confirm the device becomes Offline.
- Check dashboard counts:
  - logged in and active devices count under Online.
  - logged in but stale/offline devices count under Logged in offline.
  - devices without today's login count under Has not logged in today.
- Confirm map pins:
  - Online is deep green.
  - Idle is gold.
  - Offline is deep red.

