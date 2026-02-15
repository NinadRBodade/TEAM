# 🛡️ SecureStep - Society Safety System

<div align="center">

**A comprehensive real-time safety and verification system for residential societies**

[![Version](https://img.shields.io/badge/version-1.0.0-blue.svg)](https://github.com/NinadRBodade/TEAM)
[![Status](https://img.shields.io/badge/status-Active%20Development-green.svg)](https://github.com/NinadRBodade/TEAM)
[![License](https://img.shields.io/badge/license-MIT-orange.svg)](LICENSE)

[Features](#-key-features) • [Architecture](#-architecture) • [Tech Stack](#-technology-stack) • [Documentation](#-documentation) • [Getting Started](#-getting-started)

</div>

---

## 📋 Overview

**SecureStep** is an advanced safety platform that enables residents to request emergency assistance, verify themselves through biometric authentication, and allows guards, agents, and police to respond efficiently through mobile apps and web portals.

### 🎯 Project Information

| **Attribute** | **Details** |
|---------------|-------------|
| **Version** | 1.0.0 |
| **Status** | Active Development |
| **Last Updated** | February 14, 2026 |
| **Target Launch** | Q2 2026 (MVP) |

---

## ✨ Key Features

### 🚨 Emergency SOS System
- **One-tap emergency alerts** with real-time GPS tracking
- **Automatic face capture** during SOS for verification
- **Instant notifications** to guards and security personnel
- **Live tracking dashboard** for police and agents
- **Complete SOS history** with status tracking

### 👤 Biometric Authentication
- **Face Recognition** with 80%+ accuracy threshold
- **Liveness Detection** to prevent spoofing
- **Encrypted face embeddings** using AES-256
- **Multi-capture registration** for improved accuracy
- **Sub-3-second verification** time

### 📱 QR Code Verification
- **Dynamic QR generation** with custom validity periods
- **Offline QR support** with pre-generated codes
- **Secure verification** with unique signatures
- **Printable codes** for visitor management
- **Auto-refresh** when online

### 📝 Complaint Management
- **Easy complaint filing** with photo/video attachments
- **Real-time status tracking** (filed → under review → resolved)
- **Escalation system** to police for serious issues
- **Response timeline** with agent comments
- **Category-based organization**

### 👮 Multi-Role Access
- **Residents**: Request SOS, file complaints, view history
- **Guards**: Respond to emergencies, verify residents
- **Agents**: Manage guards, monitor incidents, analytics
- **Police**: View incidents, dispatch units, generate reports
- **Admin**: Full system access and user management

### 🌐 Real-Time Communication
- **Socket.IO WebSocket** for instant updates (<1s latency)
- **Push notifications** for critical events
- **Email alerts** for important updates
- **Offline support** with automatic sync

---

## 🏗️ Architecture

### High-Level System Design

```
┌────────────────────────────────────────────────────────┐
│                    CLIENT LAYER                        │
├────────────────────────────────────────────────────────┤
│  Flutter App     │  Admin Portal   │  Police Portal   │
│  (Mobile)        │  (Web)          │  (Web)           │
└────────┬─────────┴────────┬─────────┴──────┬──────────┘
         │                  │                │
         │            HTTP/REST          WebSocket
         │                  │                │
┌────────┼──────────────────┼────────────────┼──────────┐
│        │    API GATEWAY / LOAD BALANCER    │          │
│        └──────────────────┬────────────────┘          │
│                           │                            │
│        ┌──────────────────▼────────────────┐          │
│        │   APPLICATION LAYER                │          │
│        │   - Express.js Server Cluster      │          │
│        │   - Socket.IO Server               │          │
│        │   - Auth, SOS, Face Recognition    │          │
│        │   - QR, Notifications, Complaints  │          │
│        └──────────┬────────────┬────────────┘          │
│                   │            │                        │
│        ┌──────────▼──┐    ┌───▼──────────────┐        │
│        │ DATA LAYER  │    │ EXTERNAL SERVICES │        │
│        │ - MongoDB   │    │ - Google ML Kit   │        │
│        │ - Redis     │    │ - AWS S3          │        │
│        │ - Storage   │    │ - Google Maps     │        │
│        └─────────────┘    └───────────────────┘        │
└────────────────────────────────────────────────────────┘
```

### Core Components

| **Component** | **Technology** | **Purpose** |
|---------------|----------------|-------------|
| API Server | Node.js + Express | REST API endpoints |
| Real-time | Socket.IO | WebSocket connections |
| Database | MongoDB | Data persistence |
| Cache | Redis | Session & message queue |
| File Storage | AWS S3 / Local | Documents, images, videos |
| ML Services | Google ML Kit | Face detection, OCR |
| Maps | Google Maps API | Location visualization |
| Auth | JWT + bcrypt | Authentication |

---

## 💻 Technology Stack

### Frontend (Mobile)
- **Framework**: Flutter (Dart)
- **Architecture**: MVVM/Provider
- **Platforms**: iOS 12.0+, Android 7.0+
- **Features**: Camera, GPS, Biometric Auth

### Frontend (Web Portals)
- **Languages**: HTML5, CSS3, JavaScript (ES6+)
- **Browsers**: Chrome, Firefox, Safari, Edge (latest 2 versions)
- **Features**: Responsive, Dark Mode, Accessibility (WCAG 2.1 AA)

### Backend
- **Runtime**: Node.js 18+
- **Framework**: Express.js
- **Database**: MongoDB 5.0+
- **Cache**: Redis 7.0+
- **Real-time**: Socket.IO 4.5+
- **Message Queue**: Redis / RabbitMQ

### Infrastructure
- **Hosting**: AWS / GCP / Azure
- **Container**: Docker
- **Orchestration**: Kubernetes
- **Monitoring**: Prometheus + Grafana
- **Logging**: ELK Stack
- **CI/CD**: GitHub Actions / GitLab CI

---

## 🗄️ Data Model

### Key Collections

#### Users
```javascript
{
  _id: ObjectId,
  email: String (unique),
  password: String (bcrypt hashed),
  name: String,
  phone: String,
  role: String (resident|guard|agent|police|admin),
  status: String (active|inactive|banned),
  profile: { address, emergency_contacts, avatar_url },
  settings: { notifications_enabled, push_notifications }
}
```

#### SOS
```javascript
{
  _id: ObjectId,
  resident_id: ObjectId,
  location: { type: "Point", coordinates: [lng, lat] },
  status: String (active|acknowledged|resolved),
  face_image: String (S3 URL),
  face_embedding: Binary (encrypted),
  acknowledged_by: ObjectId,
  resolved_by: ObjectId,
  blockchain_hash: String (optional)
}
```

#### Complaints
```javascript
{
  _id: ObjectId,
  resident_id: ObjectId,
  category: String (noise|maintenance|security|other),
  description: String,
  attachments: [{ url, type, size }],
  status: String (filed|under_review|resolved|closed),
  assigned_to: ObjectId,
  priority: String (low|medium|high|urgent)
}
```

---

## 🔐 Security Features

### Authentication & Authorization
- **JWT Tokens** with 24-hour expiry
- **Refresh Tokens** valid for 30 days
- **bcrypt Password Hashing** (12 salt rounds)
- **Role-Based Access Control (RBAC)**
- **Token Blacklisting** for revoked sessions

### Data Encryption
- **At Rest**: AES-256-GCM for sensitive data
- **In Transit**: TLS 1.3 for all communications
- **Face Embeddings**: Encrypted before storage
- **PII Data**: Name, phone, location encrypted
- **File Storage**: AWS S3 server-side encryption

### API Security
- **Rate Limiting**: 100 requests/min per user
- **CORS Configuration**: Restricted origins
- **Input Validation**: Joi schema validation
- **XSS Protection**: Input sanitization
- **SQL Injection Prevention**: Parameterized queries
- **Security Headers**: Helmet.js middleware

---

## 📊 Performance Targets

| **Metric** | **Target** |
|------------|-----------|
| Page Load Time | < 3 seconds |
| API Response Time | < 500ms (95th percentile) |
| SOS Notification Latency | < 3 seconds |
| Face Recognition | < 3 seconds |
| QR Scan Recognition | < 2 seconds |
| Real-time Updates | < 1 second |
| Concurrent Users | 10,000+ |
| Uptime SLA | 99.9% |

---

## 📡 API Structure

### Base URL
```
https://api.securestep.com/v1
```

### Key Endpoints

#### Authentication
```
POST   /auth/register          - User registration
POST   /auth/login             - User login
POST   /auth/logout            - User logout
POST   /auth/refresh-token     - Refresh JWT token
POST   /auth/forgot-password   - Password reset
```

#### SOS
```
POST   /sos/create             - Create emergency request
GET    /sos/list               - List all SOS requests
GET    /sos/:id                - Get SOS details
PUT    /sos/:id/acknowledge    - Acknowledge SOS
PUT    /sos/:id/resolve        - Resolve SOS
GET    /sos/active             - Get active emergencies
GET    /sos/history            - Get SOS history
```

#### Face Recognition
```
POST   /face/register          - Register face data
POST   /face/verify            - Verify face
GET    /face/:userId           - Get face data
DELETE /face/:userId           - Delete face data
```

#### QR Codes
```
GET    /qr/generate            - Generate QR code
POST   /qr/verify              - Verify QR code
GET    /qr/list                - List user's QR codes
DELETE /qr/:id                 - Delete QR code
```

#### Complaints
```
POST   /complaints/create      - File complaint
GET    /complaints/list        - List complaints
GET    /complaints/:id         - Get complaint details
PUT    /complaints/:id         - Update complaint
POST   /complaints/:id/respond - Add response
PUT    /complaints/:id/escalate - Escalate to police
```

---

## 🚀 Getting Started

### Prerequisites
- Node.js 18+
- MongoDB 5.0+
- Redis 7.0+
- Flutter SDK (for mobile app)
- AWS Account (for S3 storage)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/NinadRBodade/TEAM.git
   cd TEAM
   ```

2. **Install backend dependencies**
   ```bash
   cd backend
   npm install
   ```

3. **Configure environment variables**
   ```bash
   cp .env.example .env
   # Edit .env with your configuration
   ```

4. **Start MongoDB and Redis**
   ```bash
   # MongoDB
   mongod --dbpath /path/to/data

   # Redis
   redis-server
   ```

5. **Run the backend**
   ```bash
   npm run dev
   ```

6. **Run the mobile app**
   ```bash
   cd ../
   flutter pub get
   flutter run
   ```

---

## 📖 Documentation

This repository contains comprehensive documentation:

- **[design.md](design.md)** - Complete system design document including:
  - Architecture diagrams
  - Data models and schemas
  - API specifications
  - Security architecture
  - Deployment strategies
  - Real-time communication flows

- **[requirements.md](requirements.md)** - Detailed requirements document including:
  - Functional requirements (FR-*)
  - Non-functional requirements (NFR)
  - Use cases
  - Acceptance criteria
  - Performance targets
  - Compliance requirements

---

## 🎯 Use Cases

### UC-001: Emergency SOS Request
**Actor**: Resident  
**Flow**:
1. Resident taps SOS button
2. Location and face photo captured
3. Guards notified in real-time
4. Guard responds with verification
5. Incident resolved and logged

### UC-002: Guard Verification
**Actor**: Guard  
**Flow**:
1. Guard receives SOS notification
2. Guard navigates to resident location
3. Guard performs face/QR verification
4. Guard marks SOS acknowledged
5. Guard updates status when resolving

### UC-003: Complaint Filing
**Actor**: Resident  
**Flow**:
1. Resident opens complaints
2. Fills complaint form with evidence
3. Submits complaint
4. Agent reviews and responds
5. Complaint tracked to resolution

---

## 🔄 Real-Time Events

### Socket.IO Events

#### Client → Server
```javascript
'user:connect'          // User comes online
'user:location'         // Location update
'sos:create'            // Create new SOS
'sos:acknowledge'       // Acknowledge SOS
```

#### Server → Client
```javascript
'sos:created'           // New SOS broadcast
'sos:acknowledged'      // SOS acknowledged
'sos:resolved'          // SOS resolved
'notification:new'      // New notification
'user:online'           // User status change
```

---

## 🛣️ Roadmap

### Q2 2026 - MVP Launch
- [x] Core authentication system
- [x] SOS emergency system
- [x] Face recognition
- [x] QR code verification
- [ ] Basic complaint management
- [ ] Mobile app (iOS/Android)

### Q3 2026 - Enhanced Features
- [ ] Advanced analytics dashboard
- [ ] Police dispatch system
- [ ] Multi-language support
- [ ] Offline mode improvements
- [ ] Performance optimization

### Q4 2026 - Full Release
- [ ] Blockchain integration
- [ ] AI-powered threat detection
- [ ] Advanced reporting
- [ ] Third-party integrations
- [ ] Enterprise features

---

## 📊 System Requirements

### Mobile App
- **iOS**: 12.0 or higher
- **Android**: 7.0 (API 24) or higher
- **Storage**: Minimum 50MB
- **Permissions**: Camera, Location, Notifications

### Web Portals
- **Browsers**: Chrome, Firefox, Safari, Edge (latest 2 versions)
- **Internet**: Broadband connection recommended
- **Resolution**: 1280x720 minimum

---

## 🤝 Contributing

We welcome contributions! Please follow these guidelines:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 👥 Team

**Development Team**  
SecureStep Project  
Last Updated: February 14, 2026

---

## 📞 Support

For questions, issues, or feature requests:
- **GitHub Issues**: [Create an issue](https://github.com/NinadRBodade/TEAM/issues)
- **Email**: support@securestep.com
- **Documentation**: See [design.md](design.md) and [requirements.md](requirements.md)

---

<div align="center">

**Built with ❤️ for safer communities**

[⬆ Back to Top](#️-securestep---society-safety-system)

</div>
