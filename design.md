# LILY AI – System Design Document

## 1. High-Level Architecture

LILY AI follows a modular layered architecture:

1. Frontend Layer (User Interface)
2. AI Processing Core
3. Automation Execution Layer
4. Integration Layer

---

## 2. System Components

### 2.1 Frontend Layer

- Microphone Input
- Audio Output (TTS)
- Minimal GUI Dashboard (optional)

Function:
Captures user voice and delivers feedback.

---

### 2.2 AI Core (The Brain)

#### a) Speech-to-Text Module
- Converts Hinglish speech into text.
- Uses Whisper or equivalent STT engine.

#### b) Intent Classification Module
- Uses LLM (GPT-4o-mini / Llama-3).
- Extracts:
  - Intent (Send Message, Open App)
  - Entities (App Name, Contact Name)

#### c) Context Memory Module
- Stores nicknames and user preferences.
- Maintains session context.

---

### 2.3 Automation Layer (The Hands)

#### Windows Automation Module
- PyAutoGUI for mouse/keyboard control.
- Subprocess calls for app launching.
- WhatsApp Web automation.

#### Android Automation Module
- ADB bridge.
- Intent API triggering.
- Tasker integration (optional).

---

### 2.4 Integration Layer

- WhatsApp Web
- UPI apps
- Zomato (simulated)
- Future Government APIs

---

## 3. Process Flow

1. User speaks command.
2. STT converts speech to text.
3. LLM extracts intent and entities.
4. Automation engine selects platform module.
5. Action is executed.
6. TTS confirms completion.

---

## 4. Data Flow Design

Voice Input → STT → Text → LLM → Structured Command JSON → Automation Engine → Device Action → TTS Feedback

---

## 5. Deployment Architecture

### MVP Deployment
- Local Python runtime
- API-based LLM inference
- USB-connected Android device

### Future Deployment
- Hybrid local + cloud model
- On-device small LLM
- Secure API gateway for integrations

---

## 6. Design Principles

- India-first language support
- Modular extensibility
- Low-cost deployment
- Action-oriented AI agent model
- Privacy-conscious architecture

---

## 7. Future Design Enhancements

- Offline LLM support
- Edge-device optimization
- Enterprise dashboard
- Secure Aadhaar-based authentication layer
