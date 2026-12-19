# FLIGHT BOOKING SYSTEM

---

## 📋 Overview

This project explores an **online flight booking system**. The documentation covers detailed business requirements, software requirements, and interface design.
> ⚠️ **Disclaimer:** This is a simulated project created for learning and portfolio purposes only. All personas, metrics, business rules, and figures (e.g., conversion rate, commission, uptime targets) are assumptions and are not based on a real company or real data. The system is not affiliated with any airline or booking platform.

### 🎯 Project Goals

- ✅ Reduce ticket search time from **30 minutes -> 10 minutes**
- ✅ Increase the conversion rate by **40%**
- ✅ Support **1000+ concurrent users**
- ✅ Maintain **99.9% uptime**
- ✅ Generate revenue through a **2-5% commission per booking**

---

## 📁 Documentation Structure

```
Flight_Booking_System_Documentation/
├── 01_BRD.pdf                    # Business requirements document
├── 02_SRS.pdf                    # Software requirements specification
├── 03_User_Stories.pdf           # 15 detailed user stories
├── 04_Diagrams.pdf               # Architecture diagrams
└── README.md                     # This document
```

---

## 📄 Document Details

### 1️⃣ BRD (Business Requirements Document) - `01_BRD.pdf`

**Main content:**
- Executive summary
- 3 user personas (Sarah - business traveler, John - tourist, Maria - travel agency owner)
- 6 business objectives
- 8 business rules
- 7 main use cases

**Pages:** 16

---

### 2️⃣ SRS (Software Requirements Specification) - `02_SRS.pdf`

**Main content:**

**Functional Requirements (13 features):**
- FR01: Registration & Login
- FR02: Flight Search
- FR03: Filter & Sort
- FR04: View Flight Details
- FR05: Seat Selection
- FR06: Passenger Information Entry
- FR07: View Price Breakdown
- FR08: Payment Processing
- FR09: Booking Confirmation
- FR10: Booking Management
- FR11: Booking Modification
- FR12: Booking Cancellation
- FR13: Notifications & Reminders

**Non-Functional Requirements:**
- **Performance:** < 3s search, < 2s filtering, 1000+ users
- **Security:** HTTPS, PCI DSS Level 1, AES-256 encryption
- **Reliability:** 99.9% uptime, 6-hour backups
- **Scalability:** Horizontal scaling, CDN, Redis cache
- **Usability:** WCAG 2.1 AA, 3 languages (English, Vietnamese, Thai)

**Pages:** 16

---

### 3️⃣ User Stories - `03_User_Stories.tex`

**15 user stories with acceptance criteria:**

| ID | Title | Priority | Points |
|----|-------|----------|--------|
| US001 | Search flights | CRITICAL | 8 |
| US002 | Filter search results | CRITICAL | 5 |
| US003 | Sort results | HIGH | 3 |
| US004 | View flight details | CRITICAL | 5 |
| US005 | Select aircraft seat | HIGH | 8 |
| US006 | Enter passenger information | CRITICAL | 8 |
| US007 | View price breakdown | CRITICAL | 3 |
| US008 | Make payment | CRITICAL | 13 |
| US009 | Receive booking confirmation | CRITICAL | 5 |
| US010 | View booking list | HIGH | 5 |
| US011 | View booking details | HIGH | 5 |
| US012 | Modify booking | MEDIUM | 13 |
| US013 | Cancel booking | HIGH | 8 |
| US014 | Receive flight notifications | MEDIUM | 5 |
| US015 | Set price alerts | MEDIUM | 8 |

**Total:** 102 Story Points | **Pages:** 13

---

### 4️⃣ Diagrams - `04_Diagrams.tex`

**Includes 8 diagrams:**

1. **System Flowchart** - Main workflow from start to finish
2. **BPMN Diagram** - Detailed business process diagram
3. **DFD Level 0** - Context diagram (customer ↔ system ↔ airline)
4. **DFD Level 1** - 6 processes with 5 data stores
5. **Use Case Diagram** - 9 main use cases
6. **Wireframe 01** - Flight search interface
7. **Wireframe 02** - Information entry & payment interface
8. **Wireframe 03** - Booking confirmation interface

**Pages:** 10

## 📝 Recommended Reading Order

```
1️⃣  README.md (this document) ← Start here
    ↓
2️⃣  01_BRD.pdf (Understand the business needs)
    ↓
3️⃣  02_SRS.pdf (Detailed technical requirements)
    ↓
4️⃣  03_User_Stories.pdf (Specific features)
    ↓
5️⃣  04_Diagrams.pdf (Architecture visualization)
```

## 👤 Author

- **Name:** Tran Thi Thuy Tien
- **Role:** IT Business Analyst
- **Contact:** [LinkedIn](https://www.linkedin.com/in/ttttien1003)

## 📌 Document Status

- **Version:** 1.0
- **Status:** Final
- **Language**: Vietnamese
- **Last updated:** April 2026

## 🔍 Scope & Assumptions

- **In scope:** Flight search, booking, payment, booking management, notifications.
- **Out of scope:** Hotel/car rental booking, loyalty programs, mobile native apps.
- **Assumptions:** Airline data is provided through a third-party API; payment is handled by a PCI DSS-compliant gateway.

## 📚 Glossary

| Term | Meaning |
|------|---------|
| BRD | Business Requirements Document |
| SRS | Software Requirements Specification |
| DFD | Data Flow Diagram |
| BPMN | Business Process Model and Notation |
| FR | Functional Requirement |

---

## 📄 License

This documentation was created for educational and job-application purposes only. It is a fictional case study and is not intended for commercial use.
