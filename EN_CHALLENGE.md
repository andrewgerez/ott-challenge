# 🎬 Technical Challenge — Streaming Platform (Full Stack)

## 📖 Table of Contents

- [Objective](#-objective)
- [General Requirements](#-general-requirements)
- [Backend](#-backend)
- [Frontend](#-frontend)
- [Authentication](#-authentication-frontend)
- [Bonus Features](#-bonus-features-optional)
- [Delivery](#-delivery)
- [Evaluation](#-evaluation-criteria)
- [Notes](#️-final-notes)

---

## 📌 Objective

Build a **full stack** streaming platform application with focus on:
- ✅ Clean architecture
- ✅ Code organization
- ✅ Best practices
- ✅ User experience

---

## 🧱 General Requirements

### Mandatory Stack

- **Language**: TypeScript 100%
- **ORM**: Prisma
- **Backend Testing**: Vitest

### Architecture

Choose one approach:

- **Monorepo** (recommended): Next.js + tRPC
- **Separate Apps**: React (Vite) + Fastify, Express, Hono, etc

---

## 🔐 Backend

### Required Functionality

Your API must implement:

#### 🔑 Authentication
- [ ] User registration
- [ ] User login
- [ ] Credential validation

#### 👥 Profile System
- [ ] A user can have multiple profiles
- [ ] Each profile contains:
  - Name
  - Avatar (string or URL)
- [ ] List user profiles
- [ ] Create new profile
- [ ] Select active profile

### Suggested Architecture

Organize backend in **layers**:

```
src/
├── controllers/routers   # HTTP handlers / tRPC endpoints
├── services/             # Business logic
├── repositories/         # Data access
├── dtos/                 # Data Transfer Objects
├── models/               # Prisma schemas
└── tests/                # Unit tests
```

### Database (Prisma)

**Minimum required models**:

```prisma
model User {
  id       String   @id @default(cuid())
  email    String   @unique
  password String
  profiles Profile[]
}

model Profile {
  id     String @id @default(cuid())
  name   String
  avatar String
  userId String
  user   User   @relation(fields: [userId], references: [id])
}
```

### Testing with Vitest

**Required test coverage**:

- [ ] User registration
- [ ] Login with valid/invalid credentials
- [ ] Profile creation
- [ ] List user profiles
- [ ] Data validation

---

## 🎨 Frontend

### Required Pages

#### 🔐 Authentication
- [ ] **Login** screen
- [ ] **Sign Up** screen

#### 👤 Profile Selection
- [ ] Display available profiles
- [ ] Select active profile
- [ ] Proceed to Home

#### 🏠 Home (Main Page)
- [ ] **Hero Banner** (featured movie/show)
- [ ] **Content Carousels** (e.g., Featured, Most Watched, etc)
- [ ] Menu to logout / switch profile

### TMDB API Integration

Consume the **free The Movie Database (TMDB) API**:

- [ ] Fetch featured movies
- [ ] Populate hero banner
- [ ] Populate carousels
- [ ] Display information (title, synopsis, poster)

> 💡 **Tip**: You don't need to store TMDB data in your backend. Fetch from the API when loading the page.

### UI/UX

- Clear and functional interface
- Responsive design (mobile, desktop)
- Visual feedback to users (loading, errors)

---

## 🧠 Bonus Features (Optional)

Consider implementing to stand out:

### Backend & Validation
- [ ] **Zod** for schema validation
- [ ] JWT or Sessions for secure authentication
- [ ] Standardized error handling

### Frontend
- [ ] **React Query** / **TanStack Query** for data state management
- [ ] **Tailwind CSS** + **shadcn/ui** for modern UI
- [ ] Infinite scroll in carousels
- [ ] Content search functionality

### DevOps & Infrastructure
- [ ] **Docker** and `docker-compose` for local environment
- [ ] Database **seed** with sample data
- [ ] Well-documented environment variables
- [ ] Basic CI/CD (GitHub Actions)

### Code Quality
- [ ] ESLint + Prettier configured
- [ ] Pre-commit hooks (husky)
- [ ] Integration tests

---

## 📦 Delivery

### GitHub Repository

Your submission should contain:

```
ott-challenge/
├── README.md                 # Main instructions
├── .env.example              # Example variables
├── docker-compose.yml        # (Optional) Docker setup
├── backend/                  # Backend code
│   ├── src/
│   ├── package.json
│   ├── prisma/
│   │   └── schema.prisma
│   ├── vitest.config.ts
│   └── README.md
└── frontend/                 # Frontend code
    ├── src/
    ├── package.json
    └── README.md
```

### Required README

Must include:

- [ ] Brief project description
- [ ] **Prerequisites** (Node, npm/yarn, etc)
- [ ] **Installation & Setup**
  - How to configure environment variables
  - How to run Prisma migrations
  - How to seed the database
- [ ] **How to Run**
  - Backend command
  - Frontend command
  - Access URL
- [ ] **Testing**
  - How to run tests
  - Expected coverage
- [ ] **Test Credentials** (if applicable)
  - Email/password to test login

---

## 🚀 Evaluation Criteria

### Required ⭐⭐⭐
- Code works and meets requirements
- Clear architecture (separation of concerns)
- TypeScript well utilized (proper types, no `any`)
- Backend with unit tests
- Frontend connected to backend

### Important ⭐⭐
- Appropriate error handling
- Input data validation
- Code organization and cleanliness
- Clear and complete README
- Responsive and usable UI

### Bonus ⭐
- Scalable and well-structured code
- Advanced patterns (DDD, Clean Architecture)
- Integration tests
- Modern and attractive UI
- Working Docker

---

## ⏱️ Final Notes

- ✋ **Not required**: Multiple pages beyond Home
- 🎯 **Focus**: Quality over quantity
- 🛠️ **Technical decisions**: Part of the evaluation
- 📝 **Documentation**: Important for evaluators to understand your choices

---

**Good luck! 🚀**

Need help? Check the official docs:
- [Prisma Docs](https://www.prisma.io/docs/)
- [Vitest Docs](https://vitest.dev/)
- [TMDB API](https://www.themoviedb.org/settings/api)
- [tRPC Docs](https://trpc.io/) (optional)
