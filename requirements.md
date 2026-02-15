# LILY AI – Requirements Document

## 1. Project Overview

LILY AI is a cross-platform Digital Co-Pilot designed for Indian users to bridge the digital divide by enabling voice-based automation in Hinglish and regional dialects. The system executes real device-level actions on Windows and Android systems.

---

## 2. Problem Statement

Millions of Indian users face challenges in accessing digital services due to:
- Language barriers (English-dominant interfaces)
- Complex app navigation
- Low digital literacy
- Multi-step workflows in everyday applications

LILY AI simplifies device interaction using natural voice commands and automation.

---

## 3. Functional Requirements

### 3.1 Voice Input
- The system must accept voice commands via microphone.
- It must support Hinglish and selected regional dialects.
- It must convert speech to text using a Speech-to-Text engine.

### 3.2 Intent Understanding
- The system must classify user intent (e.g., send message, open app, book cab).
- It must extract entities such as app name, contact name, file name, etc.
- It must support conversational phrasing.

### 3.3 Device Automation – Windows
- Open applications.
- Control keyboard and mouse.
- Send files via WhatsApp Web.
- Execute multi-step workflows.

### 3.4 Device Automation – Android
- Trigger app actions using ADB.
- Send WhatsApp messages.
- Make phone calls.
- Navigate basic app screens.

### 3.5 Feedback System
- Provide audio confirmation via Text-to-Speech.
- Confirm task completion or failure.

### 3.6 Context Memory
- Store frequently used contacts (e.g., "Maa").
- Remember recurring actions.
- Personalize interactions.

---

## 4. Non-Functional Requirements

### 4.1 Performance
- Voice-to-action latency under 3 seconds (MVP target).
- Reliable execution with 90%+ command accuracy.

### 4.2 Scalability
- Modular architecture for adding new app integrations.
- Support expansion to government services.

### 4.3 Security
- No permanent storage of sensitive user data.
- Secure API usage for LLM services.
- User consent required for automation actions.

### 4.4 Usability
- Simple voice-first interaction.
- Minimal manual intervention required.
- Clear audio feedback.

---

## 5. Constraints

- Dependent on API availability (LLM, STT).
- Android automation requires USB debugging enabled.
- WhatsApp Web automation dependent on browser compatibility.

---

## 6. Future Requirements

- Offline mode with local LLM.
- Integration with Aadhaar, DigiLocker, and UPI.
- Enterprise automation version.
