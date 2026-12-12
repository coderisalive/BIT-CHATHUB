# BIT CHATHUB Architecture Document

This document provides a comprehensive overview of the architecture of the **BIT CHATHUB** application, detailing both the High-Level Design (HLD) and Low-Level Design (LLD).

## Table of Contents
1. [Introduction](#introduction)
2. [High-Level Design (HLD)](#high-level-design-hld)
    - [System Architecture](#system-architecture)
    - [Key Components](#key-components)
    - [Data Flow](#data-flow)
3. [Low-Level Design (LLD)](#low-level-design-lld)
    - [Backend Architecture](#backend-architecture)
    - [Frontend Architecture](#frontend-architecture)
    - [End-to-End Encryption (E2EE) Details](#end-to-end-encryption-e2ee-details)
    - [Real-time Communication](#real-time-communication)
    - [Database Schema (Firestore)](#database-schema-firestore)
4. [Deployment & Infrastructure](#deployment--infrastructure)

---

## Introduction
BIT CHATHUB is a real-time, secure chat application that features End-to-End Encryption (E2EE), multimedia sharing, WebRTC-based voice/video calling, and mini-games. The system is designed to be highly decoupled, scalable, and secure.

---

## High-Level Design (HLD)

### System Architecture
The application follows a classic client-server model heavily augmented with real-time bi-directional communication channels and a serverless database backend.

- **Frontend**: A React single-page application (SPA) built with Vite, acting as the primary interface for users.
- **Backend**: A Node.js/Express server that orchestrates real-time events via Socket.io and provides RESTful APIs for specific tasks (auth sync, file upload tokens).
- **Database**: Firebase Cloud Firestore serves as the primary persistent storage mechanism.
- **Authentication**: Firebase Authentication manages user identities.
- **Storage/Media**: ImageKit (or Cloudinary) handles media uploads, while a backend cron job ensures temporary file cleanup.

### Key Components
1. **Client Application (React)**: Handles UI/UX, local encryption/decryption, and local key storage (IndexedDB).
2. **WebSocket Server (Socket.io)**: Manages online presence, typing indicators, live message delivery, WebRTC signaling, and game state.
3. **API Server (Express)**: Exposes endpoints for fetching chat history, managing groups, and retrieving secure upload signatures.
4. **Firebase Services**: Acts as the source of truth for persistent data, authentication, and offline synchronization.

### Data Flow
1. **Authentication**: User authenticates via Firebase. The frontend sends a sync request to the Backend.
2. **Key Generation**: On first login, the client generates cryptographic keys, stores the private key locally in IndexedDB, and uploads the public key to Firestore.
3. **Messaging**:
    - **Sender**: Fetches recipient's public key -> Derives shared secret -> Encrypts message -> Sends encrypted payload via Socket.io.
    - **Backend**: Receives Socket event -> Persists encrypted payload to Firestore -> Relays event to Recipient.
    - **Recipient**: Receives Socket event -> Decrypts using local private key -> Renders message.

---

## Low-Level Design (LLD)

### Backend Architecture
Located in `backend/src/`. The backend follows a modular approach:

- **Entry Point (`index.js`)**: Configures Express, CORS, Socket.io, and mounts routes/handlers.
- **Controllers (`controllers/`)**: Handle business logic for REST endpoints (e.g., `authController.js` for key sync, `groupController.js`).
- **Socket Handlers (`socket/`)**: E.g., `callHandler.js` manages WebRTC signaling (offer, answer, ice-candidate). The main `index.js` handles message routing (`send_message`, `send_group_message`), read receipts (`mark_read`), and game events.
- **Services (`services/`)**: Contains complex domain logic. `gameService.js` manages Tic-Tac-Toe and Number Guess logic in memory.
- **Jobs (`jobs/`)**: `cleanupJob.js` utilizes `node-cron` to periodically delete media files older than 48 hours from ImageKit and Firestore to maintain storage limits and privacy.
- **Config & Middleware**: Firebase Admin SDK initialization (`config/firebaseAdmin.js`) and JWT/Token verification (`middleware/authMiddleware.js`).

### Frontend Architecture
Located in `frontend/src/`. Built with React, Vite, and Vanilla CSS.

- **State Management**: Heavily relies on React Context API.
    - `AuthContext.jsx`: Manages user session, Firebase Auth state, and cryptographic key generation/recovery routines.
    - `CallingContext.jsx`: Manages WebRTC call states (incoming call, active call).
- **Components (`components/`)**:
    - `ChatWindow.jsx`: The core messaging interface. Handles message rendering, decryption, multimedia input, and game invitations.
    - `Sidebar.jsx`: Manages the contact list, groups, and unread counts.
    - `RecoveryModal.jsx`: UI for the PBKDF2/AES-GCM based key recovery mechanism.
- **Utilities (`utils/crypto.js`)**: Centralizes the Web Crypto API logic. Handles Ed25519 keypair generation, ECDH shared secret derivation, AES-GCM encryption/decryption, and IndexedDB interactions.
- **WebRTC (`calling/useWebRTC.js`)**: A custom hook managing `RTCPeerConnection`, local/remote media streams, and Socket.io signaling.

### End-to-End Encryption (E2EE) Details
The application implements zero-knowledge encryption:
1. **Cryptographic Primitives**: `Ed25519` (Identity), `ECDH` (Key Exchange), `AES-GCM` (Symmetric Encryption), `PBKDF2` (Key Derivation).
2. **Key Storage**: 
    - **Public Key**: Stored in Firestore (`users/{uid}.publicKey`).
    - **Private Key**: Kept in the browser's `IndexedDB` (`bit-chat-keys`).
3. **Cross-Device Recovery**: 
    - Users define a "Recovery Passphrase".
    - `PBKDF2` (100k iterations) derives a Key Encryption Key (KEK) from the passphrase.
    - The Private Key is encrypted using this KEK and stored in Firestore as an `encryptedBlob`.
    - New devices fetch the blob, prompt for the passphrase, decrypt the private key, and store it in local IndexedDB.

### Real-time Communication
- **Socket Rooms**: Users join rooms based on their UID and normalized Email. Shared chat rooms are created for groups.
- **Transient vs Persistent**: Socket.io handles transient states (typing, online status, game moves) and real-time delivery. Firestore handles persistence. The backend acts as the bridge (e.g., on `send_message`, the backend writes to Firestore, gets the auto-generated ID, and emits it to the receiver).
- **WebRTC**: Peer-to-peer connection for audio/video. The backend strictly acts as a signaling server forwarding SDP offers, answers, and ICE candidates.

### Database Schema (Firestore)
- **`users/{uid}`**: Profile data, email, `publicKey`, `encryptedBlob` (for recovery).
    - Subcollection **`contacts/{contactUid}`**: Unread counts, last message preview.
    - Subcollection **`meta/{chatId}`**: Local history clearing timestamps (`clearedAt`), deleted message records.
- **`chats/{chatId}`**: 
    - Subcollection **`messages/{messageId}`**: `senderId`, `encryptedText`, `iv`, `timestamp`, `seen`, `isViewOnce`, `imageUrl`, etc.
- **`groups/{groupId}`**: Group metadata (members, admins, name).
    - Subcollection **`messages/{messageId}`**: Similar to chat messages.

---

## Deployment & Infrastructure
- **Frontend**: Designed to be hosted on static hosting providers like Vercel or Netlify.
- **Backend**: Designed to be hosted on PaaS providers like Render, Heroku, or AWS EC2.
- **Environment Variables**: Requires configuration for Firebase (Service Account for backend, API keys for frontend), ImageKit credentials, and Socket/API URLs.
