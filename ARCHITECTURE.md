# Dental Lab Order Management System - Architecture

## Project Overview

This is a full-stack dental service order management system built with React, TypeScript, Express, and PostgreSQL.

## Tech Stack

### Frontend
- **Framework**: React 18 with TypeScript
- **Build Tool**: Vite 5
- **UI Components**: shadcn/ui (Radix UI primitives)
- **Styling**: Tailwind CSS
- **Routing**: Wouter
- **Forms**: React Hook Form + Zod validation
- **State Management**: TanStack React Query

### Backend
- **Runtime**: Node.js with Express
- **Language**: TypeScript (ES Modules)
- **Database**: PostgreSQL with Drizzle ORM
- **Authentication**: Passport.js with session-based auth
- **Session Store**: PostgreSQL (connect-pg-simple)

## Project Structure

```
.
├── client/                 # Frontend React application
│   ├── src/
│   │   ├── components/     # React components
│   │   │   └── ui/        # shadcn/ui components
│   │   ├── pages/         # Page components
│   │   ├── hooks/         # Custom React hooks
│   │   └── lib/           # Utilities
│   ├── public/            # Static assets
│   └── index.html         # HTML entry point
│
├── server/                # Backend Express application
│   ├── index.ts          # Server entry point
│   ├── routes.ts         # API route definitions
│   ├── auth.ts           # Authentication logic
│   ├── db.ts             # Database connection
│   ├── vite.ts           # Vite dev server integration
│   └── storage.ts        # File storage handling
│
├── shared/               # Shared code between client/server
│   ├── db-schema.ts     # Drizzle database schema
│   └── schema.ts        # Zod validation schemas
│
├── migrations/          # Database migrations
└── package.json         # Dependencies and scripts
```

## Key Features

### 1. Client Portal (/)
- Dentists create work orders with patient information
- Tooth selection using FDI numbering system (11-48)
- Individual tooth configuration (materials, colors, work types)
- PDF generation with unique order numbers
- Orders saved to PostgreSQL database

### 2. Admin Panel (/admin/login)
- Laboratory technician dashboard
- View all incoming orders
- Filter orders by status
- Update order status (pending → in progress → completed)
- Generate PDFs for orders

## Database Schema

The database uses Drizzle ORM with the following main tables:

- **users**: Admin users for authentication
- **orders**: Work orders with patient and dentist information
- **order_items**: Individual tooth configurations per order

## API Endpoints

All API endpoints are prefixed with `/api`:

- **Authentication**:
  - POST `/api/login` - Admin login
  - POST `/api/logout` - Admin logout
  - GET `/api/user` - Get current user

- **Orders**:
  - GET `/api/orders` - List all orders
  - POST `/api/orders` - Create new order
  - GET `/api/orders/:id` - Get order details
  - PATCH `/api/orders/:id` - Update order status

## Environment Variables

Required environment variables:

```env
DATABASE_URL=postgresql://...    # PostgreSQL connection string
PORT=5000                        # Server port (default: 5000)
NODE_ENV=development            # Environment (development/production)
```

## Scripts

```bash
# Development
npm run dev          # Start dev server with hot reload

# Production
npm run build        # Build frontend + backend
npm start           # Start production server

# Database
npm run db:push     # Apply schema changes to database

# Type checking
npm run check       # Run TypeScript type checking
```

## Development Workflow

1. **Frontend**: Vite dev server with HMR running on port 5000
2. **Backend**: Express server with TSX for TypeScript execution
3. **Database**: PostgreSQL with Drizzle ORM
4. **Build**: Vite builds frontend, ESBuild bundles backend

## Default Admin Credentials

```
Username: admin
Password: admin123
```

## Deployment

The application is configured for deployment with:
- **Build command**: `npm run build`
- **Start command**: `npm start`
- **Port**: Environment variable `PORT` (default: 5000)

The server serves both the API and static frontend files in production.

## Important Notes

1. **Single Port**: Both frontend and backend run on the same port (5000)
2. **Session Storage**: Uses PostgreSQL for persistent sessions
3. **File Uploads**: Stored in local filesystem (`uploads/` directory)
4. **PDF Generation**: Uses jspdf library for client-side PDF generation
5. **Authentication**: Session-based with Passport.js (not JWT)

## For AI/Code Assistants

When working with this codebase:
- The frontend is in `client/src/`
- The backend is in `server/`
- Shared types and schemas are in `shared/`
- Database schema is defined in `shared/db-schema.ts`
- All forms use React Hook Form + Zod validation
- UI components follow shadcn/ui patterns
- The app uses TypeScript strict mode
- ES Modules are used throughout (not CommonJS)
