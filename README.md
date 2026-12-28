# Halal Dine 🍽️

**Discover halal restaurants around you.**

Halal Dine is a restaurant discovery platform designed to help people find halal restaurants with greater confidence. Users can discover restaurants, search by name, explore nearby places, filter by city and view halal verification information.

The platform aims to make halal restaurant discovery easier, more transparent and accessible, starting with Kerala, India.

---

## ✨ Features

### Customer Features

- User registration and authentication.
- Email verification.
- Login and logout.
- Forgot password and password reset.
- Google Sign-In.
- Search restaurants by name.
- Discover restaurants based on location.
- Find restaurants near the user's current location.
- Filter restaurants by city.
- Filter restaurants by currently open status.
- View restaurant details.
- View halal verification status.
- Report incorrect restaurant information.

### Restaurant Owner Features

- Restaurant ownership registration and verification.
- Manage restaurant information.
- Update restaurant details.
- Manage restaurant-specific information.
- Access owner features based on backend permissions.

### Admin Features

- Manage users and restaurants.
- Review restaurant ownership requests.
- Manage halal verification workflows.
- Review reported restaurants.
- Manage platform information.

*Feature availability depends on the implementation stage.*

---

## 🕌 Halal Verification System

Halal Dine aims to provide transparent halal information rather than treating every restaurant as automatically verified.

The platform uses distinct verification statuses:

| Status                    | Description                                                      |
| ------------------------- | ---------------------------------------------------------------- |
| `VERIFIED_HALAL`          | Halal status has been verified.                                  |
| `RESTAURANT_CLAIMS_HALAL` | The restaurant claims to serve halal food, but verification is not complete. |
| `VERIFICATION_PENDING`    | Verification is currently in progress.                           |
| `UNVERIFIED`              | No completed verification is available.                          |
| `VERIFICATION_EXPIRED`    | Previous verification has expired.                               |
| `REPORT_UNDER_REVIEW`     | A report concerning the restaurant is being reviewed.            |

**Important:** An unverified restaurant should not automatically be considered non-halal. Verification and restaurant ownership are separate processes.

---

## 🏗️ System Architecture

Halal Dine follows a monorepo architecture with three main applications.

| Application | Technology                          | Responsibility                        |
| ----------- | ----------------------------------- | ------------------------------------- |
| Mobile      | React Native, Expo, TypeScript      | Customer and restaurant-owner application |
| Web         | Next.js, React, TypeScript          | Public website and admin dashboard    |
| Backend     | NestJS, TypeScript                  | REST API and business logic           |

### Architecture Overview

```text
                    HALAL DINE
                        |
          +-------------+-------------+
          |             |             |
       Mobile          Web          Backend
      (Expo)         (Next.js)      (NestJS)
          |             |             |
          +-------------+-------------+
                        |
                   REST API
                        |
          +-------------+-------------+
          |             |             |
       PostgreSQL     Prisma       External APIs
       + PostGIS       ORM         Google Places
```

### Backend Architecture

The backend follows a modular monolith architecture using NestJS.

Responsibilities include:

- Authentication and authorization.
- User management.
- Restaurant management.
- Restaurant ownership management.
- Halal verification.
- Location-based restaurant discovery.
- Google Places integration.
- Administrative operations.

### Database

- PostgreSQL
- PostGIS for geographic and location-based queries.
- Prisma ORM for database access and migrations.

---

## 🛠️ Technology Stack

### Mobile Application

- React Native
- Expo
- TypeScript
- React Native Google Sign-In (`@react-native-google-signin/google-signin`)
- Expo SecureStore

### Web Application

- Next.js
- React
- TypeScript

### Backend

- NestJS
- Node.js
- TypeScript
- REST API
- Swagger / OpenAPI

### Database and Infrastructure

- PostgreSQL
- PostGIS
- Prisma ORM
- Redis (when needed for queues/caching)

### External Integrations

- Google OAuth 2.0 / Google Sign-In
- Google Maps Platform
- Google Places API (New)

### Development Tools

- pnpm
- Turborepo
- Git and GitHub
- Docker

---

## 📁 Project Structure

```text
Halal-Dine/
│
├── apps/
│   ├── mobile/              # React Native + Expo application
│   ├── web/                 # Next.js public website and admin dashboard
│   └── api/                 # NestJS backend
│
├── packages/
│   ├── contracts/           # Shared API contracts and types
│   ├── api-client/          # Shared API client
│   ├── validation/          # Shared validation schemas (Zod)
│   ├── config/              # Shared configurations
│   └── utils/               # Shared utilities
│
├── infrastructure/
│   └── docker/              # Docker Compose for PostgreSQL + PostGIS
│
├── docs/                    # Design system and architecture docs
│   └── design-system.md
│
├── PROJECT_CONTEXT.md       # Project architecture and implementation decisions
├── .env.example             # Environment variable template
├── package.json
├── pnpm-workspace.yaml
├── turbo.json
├── .gitignore
└── README.md
```

---

## 🚀 Getting Started

### Prerequisites

Install the following before starting development:

- Node.js >= 20
- pnpm >= 9
- Git
- Docker & Docker Compose (for local PostgreSQL + PostGIS)

### 1. Clone the Repository

```bash
git clone https://github.com/ijazahmd-dev/Halal-Dine.git
cd Halal-Dine
```

### 2. Install Dependencies

```bash
pnpm install
```

### 3. Configure Environment Variables

Copy `.env.example` to `.env` and fill in your values:

```bash
cp .env.example .env
```

Example backend environment configuration:

```env
NODE_ENV=development
PORT=3001
API_PREFIX=api
CORS_ORIGIN=http://localhost:3000

DATABASE_URL="postgresql://postgres:postgrespassword@localhost:5433/halal_dine?schema=public"
JWT_SECRET="YOUR_JWT_SECRET_MIN_32_CHARS"

GOOGLE_WEB_CLIENT_ID="YOUR_GOOGLE_WEB_CLIENT_ID"

GOOGLE_PLACES_API_KEY="YOUR_GOOGLE_PLACES_API_KEY"
# PLACES_API_TIMEOUT_MS=8000
```

Example web environment configuration:

```env
NEXT_PUBLIC_API_URL=http://localhost:3001
NEXT_PUBLIC_GOOGLE_CLIENT_ID="YOUR_GOOGLE_WEB_CLIENT_ID"
```

Example mobile environment configuration:

```env
EXPO_PUBLIC_API_URL=http://YOUR_LOCAL_IP:3001
EXPO_PUBLIC_GOOGLE_WEB_CLIENT_ID="YOUR_GOOGLE_WEB_CLIENT_ID"
EXPO_PUBLIC_GOOGLE_IOS_CLIENT_ID="YOUR_GOOGLE_IOS_CLIENT_ID"
EXPO_PUBLIC_GOOGLE_ANDROID_CLIENT_ID="YOUR_GOOGLE_ANDROID_CLIENT_ID"
```

> **Security considerations:**
>
> - Never commit `.env` files or signing keystores.
> - Never expose `GOOGLE_PLACES_API_KEY` or `JWT_SECRET` in mobile or browser code.
> - Store production credentials securely.
> - Restrict API keys to the required APIs and application environment.
> - Use appropriate OAuth client IDs for each platform.

### 4. Database Setup

Start the local PostgreSQL + PostGIS container:

```bash
pnpm run docker:up
```

Run Prisma commands from the root workspace:

```bash
pnpm run db:generate
pnpm run db:migrate
```

### 5. Start Development

Start all applications from the root workspace:

```bash
pnpm run dev
```

- **API & Swagger Docs:** [http://localhost:3001/api/docs](http://localhost:3001/api/docs)
- **API Health Check:** [http://localhost:3001/api/health](http://localhost:3001/api/health)
- **Web App (Public):** [http://localhost:3000](http://localhost:3000)
- **Admin Dashboard:** [http://localhost:3000/admin](http://localhost:3000/admin)
- **Mobile App:** Expo CLI launches in terminal (press `a` for Android, `i` for iOS, `w` for Web)

---

## 🧰 Useful Commands

| Command                | Description                                              |
| ---------------------- | -------------------------------------------------------- |
| `pnpm run build`       | Build all shared packages and applications via Turborepo |
| `pnpm run check-types` | Typecheck all monorepo workspaces                        |
| `pnpm run format`      | Run Prettier formatter across repository                 |
| `pnpm run docker:up`   | Start local PostGIS Docker container                     |
| `pnpm run docker:down` | Stop local PostGIS Docker container                      |
| `pnpm run db:migrate`  | Run Prisma database migrations                           |
| `pnpm run db:generate` | Regenerate Prisma client                                 |
| `pnpm run db:studio`   | Launch Prisma Studio GUI                                 |

---

## 🔐 Authentication

Halal Dine supports:

- Email and password registration.
- Email verification.
- Password-based login.
- Forgot password and reset password.
- Google Sign-In.
- Access-token authentication (JWT).
- Refresh-token rotation.
- Session management.
- Logout.

Authentication and authorization are enforced by the backend.

### User Roles

The platform uses global roles defined in the database schema:

- `CUSTOMER`
- `ADMIN`
- `VERIFIER`

Restaurant ownership and management permissions are handled separately through restaurant-specific `RestaurantOwner` relationships (`PRIMARY_OWNER`, `MANAGER`).

A customer can also be an approved restaurant owner or manager.

---

## 📍 Google Places Integration

Google Places API (New) (`https://places.googleapis.com/v1`) powers backend restaurant discovery under `/api/places`:

- `GET /api/places/search` — Text search for restaurants.
- `POST /api/places/nearby` — Nearby restaurant discovery using latitude, longitude, and radius.
- `GET /api/places/autocomplete` — Search-as-you-type restaurant suggestions.
- `GET /api/places/:placeId` — Place details by Google Place ID.

All requests go through the NestJS backend with explicit field masks, Zod validation, timeouts, and rate limiting. The API key is never exposed to web or mobile clients, and responses include `"Powered by Google"` attribution.

**Important:** Google Places data does not establish halal certification, and non-ID Google Places fields must not be permanently persisted in the database. Halal verification remains an independent platform workflow.

---

## 📖 API Documentation

The backend uses REST APIs and Swagger/OpenAPI documentation.

Once the backend is running, access Swagger documentation at:

```text
http://localhost:3001/api/docs
```

---

## 🔒 Security

Security is a core part of Halal Dine.

The platform follows these principles:

- Backend-enforced authorization.
- Secure password hashing (Argon2id).
- Email verification.
- Refresh-token rotation.
- Secure session management.
- Protected environment variables.
- Restricted external API keys.
- Input validation (Zod).
- Separation of authentication and restaurant ownership.
- Separation of restaurant ownership verification and halal verification.

---

## 🗺️ Project Roadmap

- [x] Monorepo architecture.
- [x] Backend authentication foundation.
- [x] User registration and email verification.
- [x] Login and logout.
- [x] Forgot password and reset password.
- [x] Google Sign-In backend integration.
- [x] Web authentication integration.
- [x] Mobile authentication integration.
- [x] Android development build setup.
- [x] Google Places API (New) backend module *(live API key verification pending)*.
- [ ] Restaurant discovery and search UI.
- [ ] Nearby restaurant discovery UI.
- [ ] City and open-now filters.
- [ ] Restaurant details and information.
- [ ] Restaurant owner onboarding.
- [ ] Ownership verification workflow.
- [ ] Halal verification workflow.
- [ ] Admin dashboard.
- [ ] Production deployment and monitoring.

---

## 🤝 Contributing

Contributions, suggestions and feedback are welcome.

If you would like to contribute:

1. Fork the repository.
2. Create a feature branch.
3. Implement your changes.
4. Test your implementation.
5. Submit a pull request.

Please follow the existing architecture and coding conventions.

---

## 📄 License

The project license has not yet been specified.

---

## 👨‍💻 Project

**Halal Dine**

A platform focused on making halal restaurant discovery easier, more transparent and accessible.

Built with React Native, Expo, Next.js, NestJS, TypeScript and PostgreSQL.
