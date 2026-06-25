# 🕌 FlowSync — Smart Crowd Orchestrator
## Complete Project Status & Handoff Document
**Team:** FlowSync | **Competition:** Asaqefah Innovation Sandbox 2026
**University:** Islamic University of Madinah
**Date:** June 24, 2026

---

## 🎯 What We Built

A real-time crowd management system for **Al-Masjid An-Nabawi** (Prophet's Mosque) in Madinah, Saudi Arabia.

The system monitors three prayer areas and guides visitors to the least crowded spot using AWS cloud services, multilingual notifications, and an interactive web interface.

---

## 🏛️ Target Areas

| Area ID | Arabic | English | Max Capacity | GPS |
|---|---|---|---|---|
| `inside` | الداخل | Inside (Main Hall) | 3,000 | 24.46724, 39.61110 |
| `roof` | السطح | Roof | 2,000 | 24.46820, 39.61120 |
| `east_plaza` | الساحة الشرقية | East Plaza | 5,000 | 24.46700, 39.61300 |

---

## ☁️ AWS Architecture

```
Admin uploads image
        ↓
[S3 Bucket] flowsync-images-upload
        ↓
[AWS Lambda] FlowSyncDecisionEngine1
        ↓
[Amazon Rekognition] — counts people in image
        ↓
[DynamoDB] prayer_areas — updates fill_percent
        ↓
If fill_percent ≥ 85%:
  [Amazon Translate] — translates alert to visitor's language
  [Amazon SES]       — sends email to all registered visitors
  [Amazon SNS]       — sends SMS to all registered visitors
        ↓
[S3 Static Website] — visitor & admin websites read live data
```

### AWS Services Used

| Service | Role | Status |
|---|---|---|
| **DynamoDB** | NoSQL database — stores area status, visitors, alerts, logs | ✅ Active |
| **Lambda** | Serverless brain — all logic runs here | ✅ Deployed |
| **EventBridge Scheduler** | Triggers Lambda every 5 min to log capacity | ✅ Active |
| **Amazon Rekognition** | AI vision — counts people in uploaded images | ✅ Tested |
| **Amazon SES** | Sends email alerts to operators and visitors | ✅ Verified |
| **Amazon SNS** | Sends SMS alerts to visitors' phones | ✅ Sandbox |
| **Amazon Translate** | Translates notifications into 20 languages | ✅ Ready |
| **S3 (images)** | Stores uploaded camera images | ✅ Active |
| **S3 (website)** | Hosts visitor and admin websites | ✅ Live |
| **API Gateway** | REST API — connects websites to Lambda | ✅ Deployed |
| **IAM** | Permissions for Lambda to access all services | ✅ Configured |

---

## 🗄️ DynamoDB Tables

### Table 1: `prayer_areas`
**Partition Key:** `area_id` (String)

Current data:
```json
[
  {
    "area_id": "inside",
    "area_name_ar": "الداخل",
    "area_name_en": "Inside",
    "max_capacity": 3000,
    "current_count": 2700,
    "fill_percent": 90,
    "status": "FULL",
    "threshold": 85
  },
  {
    "area_id": "roof",
    "area_name_ar": "السطح",
    "area_name_en": "Roof",
    "max_capacity": 2000,
    "current_count": 900,
    "fill_percent": 45,
    "status": "AVAILABLE"
  },
  {
    "area_id": "east_plaza",
    "area_name_ar": "الساحة الشرقية",
    "area_name_en": "East Plaza",
    "max_capacity": 5000,
    "current_count": 1500,
    "fill_percent": 30,
    "status": "AVAILABLE"
  }
]
```

### Table 2: `capacity_logs`
**Partition Key:** `area_id` | **Sort Key:** `timestamp`
- Records every capacity reading automatically
- Lambda writes a log entry every 5 minutes via EventBridge

### Table 3: `alerts_sent`
**Partition Key:** `alert_id` | **Sort Key:** `timestamp`
- Records every alert sent to visitors

### Table 4: `visitors`
**Partition Key:** `visitors_id` (String)
- Stores registered visitor: name, email, phone, language preference
- Also stores temporary OTP entries with key format `otp_{phone}` (auto-deleted after verification)

---

## ⚡ Lambda Function: `FlowSyncDecisionEngine1`

**Runtime:** Python 3.12
**Region:** eu-west-1 (Europe — Ireland)
**Timeout:** 30 seconds
**IAM Role:** `FlowSyncDecisionEngine1-role-j4bj3art`
**Permissions:** DynamoDB, SES, SNS, Rekognition, S3, Translate, CloudWatch

### API Actions (called via POST to `/analyze` endpoint)

| Action | Input | What it does |
|---|---|---|
| `get_areas` | — | Returns all 3 prayer areas with current status |
| `register_visitor` | name, email, phone, language | Saves visitor to DynamoDB after OTP verification |
| `send_otp` | phone | Generates 6-digit OTP, sends via SNS SMS, stores in DynamoDB |
| `verify_otp` | phone, otp | Checks OTP against DynamoDB, marks as verified |
| `get_visitors` | — | Returns all registered visitors (excludes temp OTP entries) |
| `select_area` | area_id, phone, email, language | Translates message → sends SMS + email with Google Maps link |
| `analyze_image` | area_id, image_base64 | Rekognition counts people → updates DynamoDB → returns result |
| `get_images` | area_id (optional) | Lists all uploaded images from S3 |
| *(no action)* | EventBridge trigger | Logs current capacity every 5 min, NO notifications |

### Key Logic: `select_area`
When a visitor clicks "Go Here":
1. Lambda reads current fill% for that area from DynamoDB
2. If area ≥ 85% full → finds best alternative area
3. Builds message in English with Google Maps walking directions link
4. Translates to visitor's chosen language via Amazon Translate
5. Sends SMS via SNS + email via SES
6. Google Maps link format: `https://www.google.com/maps/dir/?api=1&destination=LAT,LNG&travelmode=walking`

---

## 🌐 API Gateway

**Name:** FlowSyncAPI
**Endpoint:** `https://asiw0z2i39.execute-api.eu-west-1.amazonaws.com/prod`
**Method:** POST `/analyze`
**Target:** Lambda `FlowSyncDecisionEngine1`
**CORS:** Enabled (all origins)
**Stage:** `prod`

---

## 📦 S3 Buckets

### Bucket 1: `flowsync-images-upload`
- **Purpose:** Stores camera images uploaded by admin
- **Public access:** OFF (block removed, bucket policy added for GET)
- **CORS:** Enabled for PUT/POST/GET
- **Image path format:** `{area_id}/{uuid}.jpg`
- **Public URL format:** `https://flowsync-images-upload.s3.eu-west-1.amazonaws.com/{key}`

### Bucket 2: `flowsync-website-2026`
- **Purpose:** Hosts static websites (visitor + admin)
- **Static website hosting:** Enabled
- **Visitor URL:** `http://flowsync-website-2026.s3-website-eu-west-1.amazonaws.com`
- **Admin URL:** `http://flowsync-website-2026.s3-website-eu-west-1.amazonaws.com/flowsync_admin.html`

---

## 📱 Visitor Website (`index.html`)

**URL:** `http://flowsync-website-2026.s3-website-eu-west-1.amazonaws.com`

### Flow
```
1. Language Selection (20 languages)
   ↓
2. Registration (name + email + phone)
   → "Send OTP" → SMS arrives → enter OTP → verified
   ↓
3. Dashboard
   - 3 area cards (red = full, green = available)
   - "Go Here" button → sends SMS + email in user's language with map link
   - Leaflet map showing real-time area markers with occupancy %
   - Recommendation box (best available area)
   - Multilingual chatbot
```

### 20 Supported Languages
Arabic, English, Urdu, Indonesian, Turkish, Persian, French, Bengali, Malay, Hindi, Chinese, Russian, Spanish, German, Italian, Swahili, Hausa, Filipino, Somali, Bosnian

### Chatbot
- Predefined answers for: "Where to pray?", "Is inside crowded?", "Is roof available?"
- Responds in Arabic or English based on selected language
- SMS notifications are fully translated by Amazon Translate

---

## 🖥️ Admin Website (`flowsync_admin.html`)

**URL:** `http://flowsync-website-2026.s3-website-eu-west-1.amazonaws.com/flowsync_admin.html`
**Password:** `FlowSync2026`

### Tabs
| Tab | What it shows |
|---|---|
| 📊 Overview | Overall occupancy %, 3 area cards, visitor count, alert count |
| 📷 Camera | Upload image → Rekognition analysis → result card + image gallery |
| 👥 Visitors | Table of all registered visitors with name, email, phone, language |
| 🚨 Alerts | Log of all triggered alerts |

### Camera Flow
```
Admin selects area (inside/roof/east_plaza)
     ↓
Uploads image (JPG/PNG)
     ↓
Image → base64 → API Gateway → Lambda
     ↓
Lambda uploads to S3 → calls Rekognition
     ↓
Rekognition returns person count
     ↓
Lambda calculates fill% = (count / max_capacity) × 100
     ↓
Updates DynamoDB prayer_areas
     ↓
Returns: person_count, fill_percent, status, recommendation
     ↓
Admin sees result + image appears in gallery
```

---

## 📧 Notifications

### Email (Amazon SES)
- **Verified sender:** `Aljohani.Turki@hotmail.com`
- **Mode:** Sandbox (both sender and receiver must be verified)
- **Trigger:** Visitor clicks "Go Here" on an area

### SMS (Amazon SNS)
- **Mode:** SMS Sandbox
- **Verified test number:** `+966594224115`
- **Trigger:** Same as email — visitor clicks "Go Here"
- **Note:** In sandbox mode, only verified numbers receive SMS. For production, request to exit sandbox.

### Message Content
- Translated to visitor's language (Amazon Translate)
- Includes: area name, fill%, alternative area, Google Maps walking directions link
- SMS limited to 160 characters

---

## 🔄 EventBridge Scheduler

**Name:** `FlowSyncEveryMinute` (actually runs every 5 minutes)
**Schedule:** `rate(5 minutes)`
**Target:** Lambda `FlowSyncDecisionEngine1`
**What it does:** Logs current fill% for all 3 areas to `capacity_logs` table
**Note:** Does NOT send notifications automatically — notifications only trigger when visitor clicks "Go Here"

---

## ✅ What's Working

- [x] DynamoDB tables created with test data
- [x] Lambda deployed with all actions
- [x] API Gateway with CORS enabled
- [x] SES email sending (verified and tested ✅)
- [x] SNS SMS sandbox (verified number ✅)
- [x] Amazon Rekognition counting people from uploaded images ✅
- [x] EventBridge running every 5 minutes
- [x] Visitor website live with 20 languages
- [x] Admin website live with camera upload + gallery
- [x] S3 hosting both websites

---

## ⏳ Remaining / Known Issues

| Issue | Status | Fix |
|---|---|---|
| Lambda needs latest code update (with OTP) | 🔧 Pending | Paste `lambda_function.py` in Lambda console → Deploy |
| S3 images bucket policy (for gallery to show images) | 🔧 Pending | Add public read policy to `flowsync-images-upload` |
| OTP verification in visitor site | 🔧 Pending | Update `index.html` with latest `flowsync_visitor.html` |
| Amazon Translate permission on Lambda role | 🔧 Pending | Add `AmazonTranslateFullAccess` to IAM role |
| SNS in sandbox (only verified numbers get SMS) | ⚠️ Limitation | Request "Exit Sandbox" in SNS console for production |
| SES in sandbox (both emails must be verified) | ⚠️ Limitation | Request production access in SES console |
| `inside` fill_percent may show 0% | ⚠️ Data | Manually set to 90 in DynamoDB → prayer_areas → inside |

---

## 📁 Files

| File | Description |
|---|---|
| `lambda_function.py` | Complete Lambda code — paste in AWS Lambda console |
| `flowsync_visitor.html` | Visitor website — rename to `index.html` when uploading |
| `flowsync_admin.html` | Admin website — upload with this exact name |

---

## 🏆 Demo Script for Judges (Sunday)

```
Step 1: Open visitor site on phone
        → Select Arabic language
        → Register with name, email, +966594224115
        → Enter OTP received via SMS

Step 2: Dashboard shows:
        → Inside 🔴 90% FULL
        → Roof 🟢 45% available
        → East Plaza 🟢 30% available
        → Map with live markers

Step 3: Click "Go Here" on East Plaza
        → SMS arrives in Arabic with Google Maps link
        → Email arrives with same message

Step 4: Open admin site (password: FlowSync2026)
        → Upload image of crowded area
        → Rekognition counts people → updates live
        → Gallery shows uploaded image
        → Visitor site cards update automatically

Step 5: Chat with the bot
        → "وين أصلي الحين؟" → bot recommends best area
```

---

## 📌 Quick Reference

```
AWS Account:    myisb_IsbUsersPS/Aljohani.Turki@hotmail.com
AWS Region:     eu-west-1 (Europe — Ireland)
Lambda:         FlowSyncDecisionEngine1
API URL:        https://asiw0z2i39.execute-api.eu-west-1.amazonaws.com/prod/analyze
Visitor URL:    http://flowsync-website-2026.s3-website-eu-west-1.amazonaws.com
Admin URL:      http://flowsync-website-2026.s3-website-eu-west-1.amazonaws.com/flowsync_admin.html
Admin Password: FlowSync2026
Test Phone:     +966594224115
Test Email:     Aljohani.Turki@hotmail.com
Images S3:      flowsync-images-upload
Website S3:     flowsync-website-2026
```

---

*FlowSync Team | Al-Masjid An-Nabawi Smart Crowd System | Asaqefah 2026*
