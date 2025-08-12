# Overview

AIVance is a React-based single-page application (SPA) for an AI automation consultancy company. It serves as a marketing website showcasing the company's services, case studies, testimonials, and includes a contact form for lead generation. The application uses modern web technologies including React, TypeScript, Tailwind CSS, and shadcn/ui components to create a professional, responsive interface with smooth animations and interactions.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture

The application follows a component-based architecture using React with TypeScript:

- **Framework**: React 18 with TypeScript for type safety
- **Routing**: Wouter for lightweight client-side routing
- **Styling**: Tailwind CSS with custom design tokens and shadcn/ui component library
- **State Management**: React Query (@tanstack/react-query) for server state management
- **Form Handling**: React Hook Form with Zod validation schemas
- **UI Components**: Radix UI primitives wrapped with shadcn/ui for consistent design system

The frontend is organized into logical sections:
- Navigation component with smooth scrolling between sections
- Hero section with gradient background and call-to-action buttons
- Services showcase with icon-based service cards
- Case studies with metrics and success stories
- About section highlighting company expertise
- Testimonials carousel
- Contact form with validation and submission handling
- Footer with company information and links

## Backend Architecture

The backend uses Express.js with TypeScript in a RESTful API pattern:

- **Framework**: Express.js with middleware for JSON parsing and request logging
- **Storage Layer**: Abstract storage interface with in-memory implementation (MemStorage)
- **API Endpoints**: Contact form submission and retrieval endpoints
- **Validation**: Zod schemas for request validation shared between frontend and backend
- **Development Setup**: Vite integration for hot module replacement in development

The storage layer uses an interface pattern allowing for easy switching between storage implementations. Currently implements:
- User management (username/password structure)
- Contact form submissions with metadata (timestamps, validation)

## Database Design

The application uses Drizzle ORM with PostgreSQL:

- **ORM**: Drizzle with type-safe queries and schema definitions
- **Database**: PostgreSQL (configured for Neon serverless)
- **Tables**: 
  - `users` - User authentication (id, username, password)
  - `contact_submissions` - Lead capture (id, firstName, lastName, email, company, projectType, message, createdAt)
- **Schema Management**: Drizzle Kit for migrations and schema evolution

The schema uses UUID primary keys and includes proper indexing for performance. The contact submissions table captures comprehensive lead information for sales follow-up.

## Build and Deployment

- **Build System**: Vite for frontend bundling with React plugin
- **Development**: Concurrent frontend/backend development with HMR
- **Production Build**: Separate frontend (static assets) and backend (Node.js server) builds
- **TypeScript**: Strict type checking across the entire codebase
- **Module System**: ESM modules throughout for modern JavaScript standards

# External Dependencies

## Core Framework Dependencies
- **React Ecosystem**: React 18, React DOM, React Query for state management
- **TypeScript**: Full TypeScript implementation for type safety
- **Vite**: Modern build tool with HMR and optimized bundling

## UI and Styling
- **Tailwind CSS**: Utility-first CSS framework with custom design system
- **Radix UI**: Headless UI components for accessibility and behavior
- **shadcn/ui**: Pre-built component library with consistent design patterns
- **Lucide React**: Icon library for consistent iconography

## Backend Infrastructure
- **Express.js**: Web framework for REST API
- **Drizzle ORM**: Type-safe database ORM with PostgreSQL support
- **Neon Database**: Serverless PostgreSQL hosting
- **Zod**: Runtime type validation for API requests

## Development Tools
- **ESBuild**: Fast JavaScript bundler for production builds
- **PostCSS**: CSS processing with Tailwind CSS integration
- **React Hook Form**: Form handling with validation
- **Wouter**: Lightweight routing for SPA navigation

## Replit-Specific Integrations
- **Replit Vite Plugin**: Runtime error overlay for development
- **Cartographer Plugin**: Development tooling integration
- **Development Banner**: Replit environment detection and branding

The application is designed to be easily deployable on Replit with minimal configuration while maintaining production-ready architecture patterns.