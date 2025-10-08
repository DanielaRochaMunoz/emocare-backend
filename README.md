# EmoCare Backend (NestJS)

Backend service for **Emotional Helper App (EmoCare)**, a project combining AI, IoT, and Computer Vision to detect emotions and provide real-time support for students under academic pressure.

This repository contains the **server logic**, including integration with **OpenAI API** for conversational responses, **Google Text-to-Speech (TTS)** for voice feedback, and **Firebase** for secure data storage and authentication.

---

## Features
- **Secure API endpoints** for handling chat and voice interactions.
- **Integration with OpenAI API** to generate context-aware emotional support.
- **Google TTS** for converting text-based responses into natural speech.
- **Firebase Authentication & Firestore** integration for user and session management.
- Modular, scalable architecture built with **NestJS + TypeScript**.

---

## Tech Stack
- **Framework**: [NestJS](https://nestjs.com/) (TypeScript, Node.js)
- **APIs**: OpenAI, Google Cloud Text-to-Speech
- **Database / Infra**: Firebase (Auth + Firestore)
- **Security**: Firebase Auth, environment-based secrets, access rules
- **Tools**: Yarn, Docker (optional for deployment)

---

## Getting Started

### 1. Clone repository
```bash
git clone https://github.com/DanielaRochaMunoz/emocare-backend.git
cd emocare-backend
```

### 2. Install dependencies
```bash
yarn install
```

### 3. Configure environment variables
Create a `.env` file in the root directory:

```ini
OPENAI_API_KEY=your_api_key
GOOGLE_TTS_KEY=your_api_key
FIREBASE_API_KEY=your_api_key
```

### 4. Run the app
Development mode:
```bash
yarn start:dev
```

Production mode:
```bash
yarn start:prod
```

---

## Testing

Run unit tests:
```bash
yarn test
```

End-to-end tests:
```bash
yarn test:e2e
```

Coverage report:
```bash
yarn test:cov
```

---

## Use Cases
- Students facing academic stress or presentation anxiety.
- Contextual emotional support via chat + voice.
- Secure handling of sensitive data with Firebase rules.

---

## License
This project is MIT licensed.

> Note: The backend was developed using NestJS, an open-source framework created by Kamil Myśliwiec under the MIT License.
