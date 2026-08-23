# 🏥 CareFlow - Intelligent Healthcare Appointment Management System

<div align="center">

[![Live Demo](https://img.shields.io/badge/Live%20Demo-Visit%20Now-brightgreen?style=for-the-badge&logo=vercel)](https://careflow-mz684kete-kaushiks-projects-e5375b14.vercel.app/)
[![Backend API](https://img.shields.io/badge/API-Railway-purple?style=for-the-badge&logo=railway)](https://careflow-api-production.up.railway.app/)
[![Next.js](https://img.shields.io/badge/Next.js-16.3-black?style=for-the-badge&logo=next.js)](https://nextjs.org/)
[![NestJS](https://img.shields.io/badge/NestJS-11.0-red?style=for-the-badge&logo=nestjs)](https://nestjs.com/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.7-blue?style=for-the-badge&logo=typescript)](https://www.typescriptlang.org/)
[![License](https://img.shields.io/badge/License-MIT-yellow?style=for-the-badge)](LICENSE)

**A modern, full-stack healthcare appointment management platform with AI-powered insights, Google Calendar integration, and intelligent medication reminders.**

[🚀 Live Demo](https://careflow-mz684kete-kaushiks-projects-e5375b14.vercel.app/) | [📖 Documentation](#documentation) | [🎯 Features](#-key-features) | [🛠️ Tech Stack](#-tech-stack)

</div>

---

## 📸 Screenshots

### Landing Page
![Landing Page](./screenshots/landing-page.png)
*Beautiful, responsive landing page with smooth animations and modern UI*

### Patient Dashboard
![Patient Dashboard](./screenshots/patient-dashboard.png)
*Intuitive dashboard showing appointments, medications, and quick actions*

### Doctor Booking
![Doctor Booking](./screenshots/doctor-booking.png)
*Real-time availability checking with instant slot booking*

### AI-Powered Pre-Visit Summary
![AI Summary](./screenshots/ai-summary.png)
*Gemini AI generates urgency levels, chief complaints, and suggested questions*

### Google Calendar Integration
![Calendar Integration](./screenshots/calendar-integration.png)
*Seamless two-way sync with Google Calendar for appointments*

### Medication Reminders
![Medication Reminders](./screenshots/medication-reminders.png)
*Smart medication reminders automatically synced to your calendar*

### Admin Dashboard
![Admin Dashboard](./screenshots/admin-dashboard.png)
*Comprehensive admin panel for managing doctors and viewing metrics*

### Dark Mode
![Dark Mode](./screenshots/dark-mode.png)
*Fully responsive dark mode for comfortable viewing*

### Mobile Responsive
![Mobile View](./screenshots/mobile-view.png)
*Perfect mobile experience with touch-optimized interface*

### Prescription Details
![Prescription Detail](./screenshots/prescription-detail.png)
*Complete prescription management with medication details and doctor information*

### Messaging System
![Messages](./screenshots/messages.png)
*Real-time doctor-patient messaging with notification badges*

---

## 🌟 Key Features

### 🤖 AI-Powered Intelligence
- **Gemini 2.5 Flash Integration**: Analyzes patient symptoms before appointments
- **Smart Urgency Detection**: Automatically categorizes appointment urgency (HIGH/MEDIUM/LOW)
- **AI-Generated Chief Complaints**: Summarizes patient concerns professionally
- **Suggested Questions**: AI recommends relevant questions for doctors to ask

### 📅 Google Calendar Integration
- **Two-Way Sync**: Appointments automatically appear in Google Calendar
- **Medication Reminders**: Prescription reminders sync as calendar events with smart notifications
- **Color-Coded Events**: Visual distinction between appointments and medication reminders
- **Multi-User Support**: Separate calendars for doctors and patients

### 💊 Intelligent Medication Management
- **Automated Scheduling**: Generates reminder schedules based on prescription frequency
- **Calendar Notifications**: Popup reminders 15 minutes before and at medication time
- **Prescription Tracking**: Complete medication history with prescribing doctor info
- **Flexible Frequencies**: Support for once daily, twice daily, 3x daily, and custom intervals

### 🏥 Complete Appointment Workflow
- **Real-Time Availability**: Live slot checking prevents double-booking
- **Hold System**: 15-minute hold on slots during booking process
- **Status Tracking**: HELD → CONFIRMED → COMPLETED workflow
- **Email Notifications**: Automated confirmations via Resend
- **Reschedule & Cancel**: Full control over appointment management

### 👨‍⚕️ Advanced Doctor Management
- **Dynamic Availability**: Customizable working days and hours
- **Leave Management**: Doctor leave requests with automatic slot blocking
- **Patient History**: Access to complete patient appointment history
- **Prescription System**: Create and manage prescriptions directly

### 🔒 Security & Authentication
- **JWT-Based Auth**: Secure token-based authentication
- **Role-Based Access**: Separate PATIENT, DOCTOR, and ADMIN roles
- **Argon2 Password Hashing**: Military-grade password encryption
- **OAuth 2.0**: Secure Google Calendar authorization

### 🎨 Modern User Experience
- **Responsive Design**: Perfect on mobile, tablet, and desktop
- **Dark/Light Mode**: System-aware theme with manual toggle
- **Real-Time Updates**: Instant UI updates without page refresh
- **Smooth Animations**: Polished interactions with Framer Motion
- **Accessibility**: WCAG compliant with keyboard navigation

### 📊 Admin Dashboard
- **Platform Metrics**: Total doctors, appointments, and booking statistics
- **Doctor Management**: Create, update, and deactivate doctor accounts
- **Leave Management**: Approve/manage doctor leave requests
- **Analytics**: Visual insights into platform usage

### 💬 Messaging System
- **In-App Notifications**: Real-time notification badge
- **Doctor-Patient Chat**: Direct messaging between doctors and patients
- **Read Receipts**: Track message status
- **Notification Center**: Centralized inbox for all messages

---

## 🚀 Live Demo

**Frontend**: [https://careflow-mz684kete-kaushiks-projects-e5375b14.vercel.app/](https://careflow-mz684kete-kaushiks-projects-e5375b14.vercel.app/)

**Backend API**: [https://careflow-api-production.up.railway.app/](https://careflow-api-production.up.railway.app/)

**API Documentation**: [https://careflow-api-production.up.railway.app/api/docs](https://careflow-api-production.up.railway.app/api/docs)

### Test Credentials

**Patient Account:**
- Register a new account to test patient features

**Doctor Account:**
- Contact admin to get doctor credentials

**Admin Account:**
- Contact developer for admin access

---

## 🛠️ Tech Stack

### Frontend
- **Framework**: Next.js 16.3 (React 19)
- **Language**: TypeScript 5.7
- **Styling**: Tailwind CSS 4.3
- **UI Components**: Radix UI, shadcn/ui
- **State Management**: TanStack Query
- **Animations**: Framer Motion
- **Forms**: React Hook Form
- **Theme**: next-themes
- **Deployment**: Vercel

### Backend
- **Framework**: NestJS 11.0
- **Runtime**: Node.js 20 LTS
- **Language**: TypeScript 5.7
- **Server**: Fastify
- **Database**: PostgreSQL (Neon)
- **ORM**: Prisma 5.22
- **Cache/Queue**: Redis (Upstash) + BullMQ
- **Authentication**: JWT, Passport
- **Validation**: class-validator
- **API Docs**: Swagger/OpenAPI
- **Deployment**: Railway

### AI & Integrations
- **AI**: Google Gemini 2.5 Flash
- **Email**: Resend
- **Calendar**: Google Calendar API (googleapis)
- **OAuth**: Google OAuth 2.0

### DevOps
- **Version Control**: Git + GitHub
- **Package Manager**: pnpm (monorepo)
- **CI/CD**: Vercel (frontend), Railway (backend)
- **Database Hosting**: Neon (PostgreSQL)
- **Cache Hosting**: Upstash (Redis)

---

## 🏗️ Architecture

```
CareFlow/
├── apps/
│   ├── api/              # NestJS backend
│   │   ├── src/
│   │   │   ├── admin/            # Admin management
│   │   │   ├── appointments/     # Appointment booking logic
│   │   │   ├── auth/             # JWT authentication
│   │   │   ├── calendar/         # Google Calendar integration
│   │   │   ├── doctors/          # Doctor management
│   │   │   ├── llm/              # Gemini AI integration
│   │   │   ├── medications/      # Medication tracking
│   │   │   ├── messages/         # In-app messaging
│   │   │   ├── prescriptions/    # Prescription system
│   │   │   ├── queue/            # Background jobs (BullMQ)
│   │   │   └── prisma/           # Database service
│   │   └── dist/         # Compiled JavaScript
│   │
│   └── web/              # Next.js frontend
│       ├── app/                  # App router
│       ├── components/           # React components
│       ├── lib/                  # Utilities
│       └── public/               # Static assets
│
├── packages/
│   ├── database/         # Prisma schema & migrations
│   │   ├── prisma/
│   │   │   └── schema.prisma
│   │   └── src/
│   └── shared/           # Shared types
│
└── docs/                 # Documentation & guides
```

---

## 📦 Installation & Setup

### Prerequisites
- Node.js 20 LTS or higher
- pnpm 8.x or higher
- PostgreSQL database (or Neon account)
- Redis instance (or Upstash account)
- Google Cloud Console account (for Calendar & AI)
- Resend account (for emails)

### 1. Clone Repository
```bash
git clone https://github.com/your-username/careflow.git
cd careflow
```

### 2. Install Dependencies
```bash
pnpm install
```

### 3. Environment Variables

Create `.env` files in:
- Root: `/.env`
- Backend: `/apps/api/.env`
- Database: `/packages/database/prisma/.env`

**Backend Environment Variables:**
```env
# Database
DATABASE_URL="postgresql://user:password@host:5432/database?sslmode=require"

# Redis
REDIS_URL="rediss://default:token@host:6379"

# Authentication
AUTH_SECRET="your-super-secret-key-min-32-characters"
PORT=3001
NODE_ENV=development

# AI
GEMINI_API_KEY="your-gemini-api-key"

# Email
RESEND_API_KEY="your-resend-api-key"
EMAIL_FROM="CareFlow <noreply@yourdomain.com>"

# Google OAuth
GOOGLE_CLIENT_ID="your-google-client-id"
GOOGLE_CLIENT_SECRET="your-google-client-secret"
GOOGLE_REDIRECT_URI="http://localhost:3001/calendar/callback"

# Frontend
NEXT_PUBLIC_API_URL="http://localhost:3001"
```

**Frontend Environment Variables:**
```env
NEXT_PUBLIC_API_URL="http://localhost:3001"
```

### 4. Database Setup
```bash
# Generate Prisma Client
cd packages/database
pnpm prisma generate

# Push schema to database
pnpm prisma db push

# (Optional) Seed database
pnpm prisma db seed
```

### 5. Run Development Servers

**Option A: Run All (Recommended)**
```bash
# From root directory
pnpm run dev
```

**Option B: Run Individually**
```bash
# Terminal 1 - Backend
cd apps/api
pnpm run dev

# Terminal 2 - Frontend
cd apps/web
pnpm run dev
```

### 6. Access Application
- **Frontend**: http://localhost:3000
- **Backend**: http://localhost:3001
- **API Docs**: http://localhost:3001/api/docs
- **Database UI**: Run `pnpm prisma studio` in packages/database

---

## 🚀 Deployment

### Frontend (Vercel)
1. Push code to GitHub
2. Import project on Vercel
3. Set root directory: `apps/web`
4. Add environment variable: `NEXT_PUBLIC_API_URL`
5. Deploy!

### Backend (Railway)
1. Push code to GitHub
2. Import project on Railway
3. Configure build command (see `railway.toml`)
4. Add all environment variables
5. Deploy!

---

## 🎯 Use Cases

### For Patients
- ✅ Book appointments with real-time availability
- ✅ Receive AI-powered pre-visit summaries
- ✅ Get automated email confirmations
- ✅ Sync appointments to Google Calendar
- ✅ Track medication schedules
- ✅ Receive smart medication reminders
- ✅ Message doctors directly
- ✅ View prescription history

### For Doctors
- ✅ Manage appointment calendar
- ✅ Review AI-generated patient summaries
- ✅ Access complete patient history
- ✅ Create and manage prescriptions
- ✅ Set custom availability
- ✅ Request leave (auto-blocks slots)
- ✅ Respond to patient messages
- ✅ Sync with personal Google Calendar

### For Admins
- ✅ Onboard new doctors
- ✅ View platform analytics
- ✅ Manage doctor accounts
- ✅ Approve leave requests
- ✅ Monitor system health
- ✅ Access comprehensive metrics

---

## 🔮 Future Enhancements

- [ ] Video consultation integration (Zoom/Google Meet)
- [ ] Multi-language support (i18n)
- [ ] Patient medical records upload
- [ ] Lab test result integration
- [ ] Payment gateway integration
- [ ] Insurance verification system
- [ ] Mobile app (React Native)
- [ ] Telemedicine features
- [ ] Advanced analytics dashboard
- [ ] WhatsApp notifications
- [ ] Prescription e-signature
- [ ] Multi-clinic support

---

## 🤝 Contributing

Contributions are welcome! Please follow these steps:

1. Fork the repository
2. Create a feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 👨‍💻 Author

**Kaushik Kumar**

- GitHub: [@KkaushikK18](https://github.com/KkaushikK18)
- Email: kaushikk06703@gmail.com
- Project: [CareFlow](https://careflow-mz684kete-kaushiks-projects-e5375b14.vercel.app/)

---

## 🙏 Acknowledgments

- [Next.js](https://nextjs.org/) - React framework
- [NestJS](https://nestjs.com/) - Backend framework
- [Prisma](https://www.prisma.io/) - Database ORM
- [shadcn/ui](https://ui.shadcn.com/) - UI components
- [Google Gemini](https://deepmind.google/technologies/gemini/) - AI integration
- [Vercel](https://vercel.com/) - Frontend hosting
- [Railway](https://railway.app/) - Backend hosting
- [Neon](https://neon.tech/) - PostgreSQL hosting
- [Upstash](https://upstash.com/) - Redis hosting
- [Resend](https://resend.com/) - Email service

---

<div align="center">

### ⭐ Star this repo if you find it helpful!

**Made with ❤️ by Kaushik**

[![Star on GitHub](https://img.shields.io/github/stars/KkaushikK18/Careflow---Healthcare-Appointment-Manager?style=social)](https://github.com/KkaushikK18/Careflow---Healthcare-Appointment-Manager)

</div>
