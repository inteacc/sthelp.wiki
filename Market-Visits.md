# Market Visit Module – Inteacc ST

## 1. Overview

The Market Visit Module is a field force management component of Inteacc ST used to plan, execute, and monitor sales visits. It integrates visit planning, GPS-based execution, attendance generation, and performance tracking.

The module supports:

- Visit planning and assignment  
- Visit execution with geolocation  
- Attendance generation from field activity  
- Route sequencing and monitoring  
- Performance tracking (planned vs actual)  
- Integration with TA/DA, sales orders, and market feedback  

---

## 2. User Roles

| Role | Code | Description |
|------|------|------------|
| Salesperson | sp | Can create and execute own visits |
| Supervisor | supervisor | Can monitor team activities |
| Admin | - | Full visibility and control |

---

## 3. Market Visit Planning

### 3.1 Purpose

Market Visit Planning is used to define the visits a salesperson must perform on a specific date.

---

### 3.2 Creating a Visit Plan

Steps:

1. Open Market Visit Plans  
2. Click Create  
3. Enter required information  
4. Save  

---

### 3.3 Fields

| Field | Description |
|------|------------|
| Salesperson | Assigned employee |
| Visit Date Plan | Planned date |
| Visit Type | Existing or Potential |
| Customer | Required for existing visits |
| Potential Customer Location | Required for potential visits |
| DistanceKmFromBase | Auto-calculated |

---

### 3.4 Visit Type Behavior

| Visit Type | Behavior |
|------------|----------|
| Existing Customer | Customer must be selected |
| Potential Customer | Location entered manually |

---

### 3.5 Distance Calculation

Distance is calculated automatically when the visit plan is saved.

```
Distance = Distance between:
    Salesperson Base Location (Hierarchy)
    → Customer Location
```

Source:

- Salesperson base: Salesperson.spHierarchy.latitude / longitude  
- Customer location: Customer.latitude / longitude  

Stored in:

```
MarketVisitPlan.distanceKmFromBase
```

---

## 4. Market Visit Execution

### 4.1 Purpose

Market Visit Execution records the actual visit performed by the salesperson.

---

### 4.2 Executing a Visit

Steps:

1. Open Market Visit Plans  
2. Select a plan  
3. Click Visit Action  
4. Complete visit  
5. Save  

---

### 4.3 Automatic Behavior

- Visit date = current date  
- GPS location auto captured  
- Latitude & longitude filled automatically  

---

### 4.4 Visit Fields

| Field | Description |
|------|------------|
| Visit Date | Current date |
| Visit DateTime | Actual visit timestamp |
| Customer | Linked customer |
| Visit Note | Remarks |
| Latitude / Longitude | GPS coordinates |
| Check-in Time | Start of visit |
| Check-out Time | End of visit |
| DistanceKmFromHome | Auto-calculated |
| DistanceKmFromBase | Auto-calculated |

---

## 5. Visit Performance Tracking

### 5.1 Market Visit Summary

| Field | Description |
|------|------------|
| NoOfVisitPlan | Planned visits |
| NoOfVisitComplete | Completed visits |
| VisitPercent | Completion percentage |

---

### 5.2 Formula

```
VisitPercent = (NoOfVisitComplete / NoOfVisitPlan) * 100
```

---

## 6. Route Monitoring

### 6.1 Planned Route

Sorted by:

```
MarketVisitPlan.distanceKmFromBase
```

---

### 6.2 Actual Route

Based on:

```
Check-in Time
```

Fallback:

```
visitDateTime
```

---

### 6.3 Sequence Labels

- ACTUAL #1  
- ACTUAL #2  
- ACTUAL #3  

---

## 7. Attendance Integration

### 7.1 Attendance Status

| Status | Description |
|------|------------|
| PRESENT | Normal working |
| LATE_IN | Late start |
| EARLY_OUT | Left early |
| LATE_IN_EARLY_OUT | Both |
| CHECK_IN_ONLY | No checkout |
| ABSENT | No activity |
| WEEKEND | Non-working |
| HOLIDAY | Non-working |

---

### 7.2 Day Type

| Type | Description |
|------|------------|
| WORKINGDAY | Normal day |
| WEEKEND | Weekly off |
| HOLIDAY | Declared holiday |

---

## 8. Monthly Attendance

### 8.1 Fields

| Field | Description |
|------|------------|
| CalendarDays | Total days |
| WorkingDays | Work days |
| PresentDays | Attendance |

---

### 8.2 Recalculation

Run:

```
spST_AttendanceSummaryMonthly
```

---

## 9. Data Visibility

- Salesperson: Own data  
- Supervisor: Team data  
- Admin: Full access  

---

## 10. Process Flow

## Process Flow

```mermaid
flowchart TD

A[Create Market Visit Plan] --> B[System Calculates Distance<br/>Base → Customer]
B --> C[Assign Plan to Salesperson]

C --> D[Salesperson Starts Visit]
D --> E[Open Visit Screen]

E --> F[GPS Location Captured Automatically]
F --> G[Check-in Time Recorded]

G --> H[Perform Visit<br/>Sales Order / Feedback (Optional)]
H --> I[Check-out Time Recorded]

I --> J[Visit Saved]

J --> K[Attendance Generated<br/>Present / Late / Absent]

J --> L[Update Visit Summary<br/>Plan vs Actual]

G --> M[Determine Actual Sequence<br/>Based on Check-in Time]

L --> N[Supervisor Monitoring]
M --> N

N --> O[Monthly Attendance Summary]
```

---

## 11. Key Rules

- Distance is calculated automatically per plan  
- Customer no longer stores distance  
- Actual sequence = check-in time  
- Visit drives attendance  

---

## 12. Summary

The Market Visit Module provides:

- Structured visit planning  
- GPS-based execution  
- Automatic attendance  
- Route intelligence  
- Performance tracking  

It ensures accurate field monitoring and improved sales productivity.