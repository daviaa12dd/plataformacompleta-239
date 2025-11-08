# ExecutiveAI Pro - Business Management SaaS Platform

Last updated: November 8, 2025

## Project Overview

ExecutiveAI Pro is a comprehensive full-stack SaaS business management platform featuring:
- Executive dashboard with real-time metrics
- Workspace platform (Notion-style) with pages, databases, and kanban boards
- WhatsApp Business integration via Evolution API
- Google Calendar synchronization
- Pluggy banking integration (200+ Brazilian banks)
- Biometric authentication (fingerprint/face)
- Forms platform with lead management
- File management with OCR automation
- PWA support with push notifications
- Multi-tenant architecture

## Tech Stack

### Frontend
- **Framework:** React 18 + TypeScript
- **Build Tool:** Vite 5.4
- **Styling:** Tailwind CSS + Shadcn/ui + Radix UI
- **State Management:** Zustand + React Query (TanStack)
- **Routing:** Wouter
- **Features:** PWA, Dark theme, Biometric auth

### Backend
- **Runtime:** Node.js 20 + Express.js
- **Language:** TypeScript (compiled with tsx)
- **Database:** PostgreSQL (Replit-managed) + Drizzle ORM
- **Authentication:** JWT + Sessions + Biometric (WebAuthn)
- **Features:** Multi-tenant support, Rate limiting, Background jobs

## Environment Configuration

### Required Secrets (Configured)
- ✅ `JWT_SECRET` - JWT token signing key
- ✅ `REACT_APP_SUPABASE_URL` - Supabase project URL
- ✅ `REACT_APP_SUPABASE_ANON_KEY` - Supabase anonymous key
- ✅ `DATABASE_URL` - PostgreSQL connection (auto-configured by Replit)

### Optional Secrets (Configure via UI at `/configuracoes`)
- Google Calendar API credentials
- WhatsApp Evolution API credentials
- Pluggy banking API credentials
- Sentry DSN for error monitoring
- Resend API key for emails
- Redis credentials for caching

## Project Structure

```
├── src/                          # Frontend React application
│   ├── platforms/                # Desktop/Mobile platform-specific code
│   ├── components/               # Reusable UI components
│   ├── hooks/                    # React Query hooks and custom hooks
│   └── lib/                      # Frontend utilities
├── server/                       # Backend Express API
│   ├── routes/                   # API endpoint handlers
│   │   ├── auth.ts              # Authentication routes
│   │   ├── dashboard.ts         # Dashboard metrics
│   │   ├── workspace.ts         # Workspace platform
│   │   ├── whatsapp.ts          # WhatsApp integration
│   │   ├── evolution.ts         # Evolution API
│   │   └── ...                  # Other route modules
│   ├── lib/                      # Server utilities
│   ├── middleware/               # Express middleware
│   ├── services/                 # Business logic services
│   ├── storage/                  # Data access layer
│   ├── formularios/              # Forms platform
│   ├── index.ts                  # Server entry point
│   ├── routes.ts                 # Route registration
│   └── vite.ts                   # Vite dev server integration
├── shared/                       # Shared code between frontend/backend
│   └── db-schema.ts             # Drizzle ORM schema
├── public/                       # Static assets
├── migrations/                   # Database migrations (auto-generated)
└── attached_assets/              # Documentation and guides
```

## Development Workflow

### Running the Application
```bash
npm run dev              # Start development server (port 5000)
```

The `npm run dev` command:
1. Runs `start.sh` which validates required secrets
2. Starts Express server on port 5000
3. Integrates Vite dev server for hot module replacement
4. Auto-connects to Supabase (all 12 tables)
5. Initializes background job queues
6. Seeds default database data

### Database Management
```bash
npm run db:push          # Sync schema with database
npm run db:push --force  # Force reset (caution: destructive)
```

### Building for Production
```bash
npm run build            # Build frontend assets
npm start                # Start production server
```

## Integration Features

### Supabase Auto-Connect
- Automatically connects to 12 Supabase tables on startup
- Tables: workspace_pages, workspace_databases, workspace_boards, forms, form_submissions, products, suppliers, resellers, categories, print_queue, files, dashboard_completo_v5_base
- Syncs form submissions to local PostgreSQL leads

### Authentication System
- **Multi-tenant:** Session-based authentication with JWT
- **Biometric:** WebAuthn support for fingerprint/face login
- **Default Login:** admin@example.com / (generated on first run)
- **Security:** Rate limiting (5 req/15min on auth endpoints)

### Background Jobs
- Lead synchronization from Supabase
- WhatsApp message queue processing
- Calendar event synchronization
- Limit monitoring (runs every 5 minutes)

## API Endpoints

### Core Endpoints
- `GET /health` - Health check
- `POST /api/auth/login` - User login
- `POST /api/biometric/register-start` - Register biometric credential
- `POST /api/biometric/verify` - Verify biometric authentication

### Platform Endpoints
- `GET /api/dashboard/metrics` - Dashboard metrics
- `GET /api/clients` - Client management
- `GET /api/workspace/pages` - Workspace pages
- `GET /api/kanban-leads` - Kanban lead pipeline
- `GET /api/pluggy/transactions` - Banking transactions
- `GET /api/evolution/qrcode` - WhatsApp QR code
- `GET /api/whatsapp/conversations` - WhatsApp messages

## Deployment Configuration

**Type:** VM (persistent server)  
**Build Command:** `npm run build`  
**Run Command:** `npm start`  
**Port:** 5000

The VM deployment type is required because this application:
- Maintains WebSocket connections (WhatsApp, Evolution API)
- Runs background job queues
- Requires persistent server state
- Handles real-time notifications

## Security Notes

### Development Mode
- Uses default JWT_SECRET (acceptable for dev)
- Auto-generated admin password on first run
- Multi-tenant auth can be disabled if Supabase Owner not configured

### Production Checklist
- ⚠️ **REQUIRED:** Change JWT_SECRET to a strong random value
- ⚠️ **REQUIRED:** Set CLIENT_LOGIN_PASSWORD_HASH with bcrypt hash
- ⚠️ Configure all optional services via `/configuracoes` UI
- ✅ Rate limiting is enabled
- ✅ Sessions are HTTP-only cookies
- ✅ CORS is properly configured

## Troubleshooting

### Server won't start
1. Check that all required secrets are configured
2. Verify DATABASE_URL is set (should be auto-configured)
3. Check workflow logs for error details
4. Try: `npm run db:push --force` to reset database

### Vite dev server fails
- The server has a 30-second timeout for Vite initialization
- Check for port conflicts
- Ensure node_modules are installed: `npm install`

### Supabase tables not connecting
- Verify REACT_APP_SUPABASE_URL and REACT_APP_SUPABASE_ANON_KEY
- Check Supabase project is accessible
- Review auto-connect logs in server startup

## Key Features Status

✅ **Fully Working:**
- Development server with HMR
- Database schema and migrations
- Supabase auto-connect (12/12 tables)
- Authentication system
- PWA with service worker
- Biometric authentication
- Dark theme UI
- All API endpoints

🔧 **Requires Configuration:**
- WhatsApp Business (needs Evolution API credentials)
- Google Calendar (needs OAuth credentials)
- Pluggy Banking (needs API credentials)
- Email notifications (needs Resend API key)
- Error monitoring (needs Sentry DSN)

## Recent Changes

### November 8, 2025 - Fresh GitHub Import Setup
- ✅ Imported project from GitHub repository
- ✅ Created .gitignore with proper Node.js exclusions
- ✅ Installed all npm dependencies (883 packages)
- ✅ Configured required secrets:
  - JWT_SECRET (JWT token signing)
  - REACT_APP_SUPABASE_URL (Supabase project URL)
  - REACT_APP_SUPABASE_ANON_KEY (Supabase anonymous key)
  - DATABASE_URL (auto-configured by Replit)
- ✅ Pushed database schema with Drizzle ORM
- ✅ Set up dev-server workflow on port 5000 with webview
- ✅ Verified Vite development server initialization (3s startup)
- ✅ Confirmed Supabase auto-connect (12/12 tables successfully connected)
- ✅ Database seeding completed (7 default labels created)
- ✅ Background job queues initialized (4 queues: emails, analytics, notifications, data-processing)
- ✅ Configured VM deployment with build and start commands
- ✅ Tested application - login page renders correctly with biometric support
- ✅ PWA features confirmed working (Service Worker registered)

## Next Steps

1. **Access the application** - Click the webview to see the login page
2. **Configure optional integrations** - Visit `/configuracoes` after login
3. **Test features** - Explore dashboard, workspace, forms platform
4. **Deploy to production** - Click "Deploy" button when ready
5. **Update security** - Change JWT_SECRET and admin password for production

## Support Resources

- **README.md** - Quick start guide
- **DOCUMENTATION.md** - Complete technical documentation
- **GUIA_EXPORT_OTIMIZADO.md** - Export optimization guide
- **Server logs** - Check workflow logs for server output
- **Health endpoint** - `/health` returns server status

---

**Status:** ✅ Fully operational in development mode  
**Last verified:** November 8, 2025  
**Platform:** Replit (optimized)
