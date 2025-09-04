# Overview

This is a modern full-stack business consulting website built with React, Express, and TypeScript. The application serves as a professional business consultancy platform featuring sections for services, team members, project gallery, and contact forms. It uses a monorepo structure with separate client and server directories, shared schema definitions, and implements modern web development practices including responsive design, scroll animations, and form handling.

# User Preferences

Preferred communication style: Simple, everyday language.

# System Architecture

## Frontend Architecture
- **Framework**: React 18 with TypeScript
- **Routing**: Wouter for client-side routing
- **Styling**: Tailwind CSS with shadcn/ui component library
- **State Management**: TanStack Query for server state and React hooks for local state
- **Animations**: Custom scroll-based animations using Intersection Observer API
- **Form Handling**: React Hook Form with Zod validation
- **UI Components**: Radix UI primitives with custom styling
- **Build Tool**: Vite with custom configuration for monorepo support

## Backend Architecture
- **Runtime**: Node.js with Express framework
- **Language**: TypeScript with ES modules
- **Request Handling**: RESTful API endpoints with JSON payloads
- **Validation**: Zod schemas for request/response validation
- **Error Handling**: Centralized error middleware with proper HTTP status codes
- **Development**: Custom Vite integration for HMR in development mode

## Data Storage Solutions
- **Database**: PostgreSQL configured through Drizzle ORM
- **ORM**: Drizzle with type-safe schema definitions
- **Migrations**: Drizzle Kit for database schema management
- **Fallback Storage**: In-memory storage implementation for development/testing
- **Schema Location**: Shared schema definitions in `/shared/schema.ts`

## Component Architecture
- **Design System**: shadcn/ui components with consistent theming
- **Layout**: Section-based page structure with scroll navigation
- **Responsive Design**: Mobile-first approach with Tailwind breakpoints
- **Animation System**: Custom hooks for scroll-triggered animations
- **Form Components**: Reusable form components with validation feedback

## Development Environment
- **Hot Reload**: Vite dev server with Express middleware integration
- **Type Checking**: Strict TypeScript configuration across frontend and backend
- **Path Aliases**: Configured aliases for clean imports (@/, @shared/)
- **Code Organization**: Monorepo structure with clear separation of concerns

# External Dependencies

## Database Services
- **Neon Database**: PostgreSQL serverless database (@neondatabase/serverless)
- **Connection**: Environment-based DATABASE_URL configuration

## UI Framework & Styling
- **Radix UI**: Comprehensive set of accessible UI primitives
- **Tailwind CSS**: Utility-first CSS framework for styling
- **shadcn/ui**: Pre-built component library built on Radix UI
- **Lucide React**: Icon library for consistent iconography

## Development Tools
- **Vite**: Build tool and development server
- **Replit Integration**: Custom plugins for Replit environment support
- **PostCSS**: CSS processing with Tailwind and Autoprefixer

## Form & Validation
- **React Hook Form**: Form state management and validation
- **Zod**: Schema validation for forms and API endpoints
- **Hookform Resolvers**: Integration between React Hook Form and Zod

## Data Fetching
- **TanStack Query**: Server state management and caching
- **Fetch API**: Native browser API for HTTP requests
- **Custom Query Client**: Configured with error handling and authentication behavior

## Fonts & Assets
- **Google Fonts**: Inter font family for typography
- **External Images**: Unsplash and external CDN images for content
- **Font Loading**: Optimized font loading with preconnect hints