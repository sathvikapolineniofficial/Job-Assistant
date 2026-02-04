# Ottobon Job Assistant Platform

## Overview

Ottobon is an AI-powered job assistance web application that helps users build resumes, find job matches, practice interviews, and get career guidance. The platform is built using a modern full-stack architecture with React frontend, Express backend, and PostgreSQL database integration.

## User Preferences

Preferred communication style: Simple, everyday language.

## System Architecture

### Frontend Architecture
- **Framework**: React 18 with TypeScript
- **UI Framework**: Tailwind CSS with shadcn/ui component library
- **State Management**: React hooks and context (useChat, useTheme)
- **Build Tool**: Vite with hot module replacement
- **Styling**: CSS variables for theming with dark mode support

### Backend Architecture
- **Framework**: Express.js with TypeScript
- **Runtime**: Node.js with ES modules
- **Session Management**: In-memory storage with interface for future database integration
- **API Design**: RESTful endpoints with `/api` prefix

### Database Architecture
- **ORM**: Drizzle ORM with PostgreSQL dialect
- **Database**: Neon serverless PostgreSQL
- **Schema Management**: Type-safe schema definitions with Zod validation
- **Migrations**: Drizzle Kit for database migrations

## Key Components

### Navigation System
- Fixed top navigation with logo and profile access
- Profile sidebar that slides in from left when triggered
- Back button navigation between pages
- Dark mode toggle in profile sidebar

### Chat Interface
- Floating chat bubble for AI assistance
- Context-aware responses based on user input
- Integration with different agent workflows

### AI Agent Modules
1. **Resume Builder Agent**: Upload, analyze, and enhance resumes
2. **Job Matching Agent**: Filter-based job search with questionnaire
3. **Mock Interview Agent**: AI-powered interview simulation
4. **Expert App Agent**: Career guidance (locked until other agents complete)

### Service Modules
- Marketing Agent
- Pre-Sales Agent  
- Invoice Management Agent

### UI Components
- Loading overlays with progress animations
- Modal dialogs and form components
- Card-based layouts with hover effects
- Responsive design with mobile support

## Data Flow

### User Authentication Flow
1. User accesses homepage
2. Clicks "Get Started" → redirects to academy page
3. Profile sidebar shows mock user data (Pavan with generated user ID)

### Resume Building Flow
1. User selects resume building option (upload/scratch/JD-based)
2. File upload triggers analysis loading screen
3. Extracted data displayed for review and editing
4. Enhanced resume generated and can transition to job matching

### Job Matching Flow
1. Triggered after resume completion
2. Multi-step questionnaire for preferences
3. Loading screen while matching jobs
4. Results displayed with apply functionality
5. Can transition to mock interview

### Mock Interview Flow
1. Setup screen with role confirmation
2. Quick questions for personalization
3. Loading screen for interview preparation
4. Interactive interview simulation with voice input
5. Feedback and completion screens

## External Dependencies

### UI Libraries
- Radix UI primitives for accessible components
- Lucide React for icons
- Embla Carousel for interactive elements
- React Hook Form with Zod resolvers for form validation

### Development Tools
- ESBuild for server bundling
- TypeScript for type safety
- PostCSS with Autoprefixer
- Replit-specific plugins for development environment

### Database & Backend
- Neon Database serverless PostgreSQL
- Drizzle ORM with migrations
- Connect-pg-simple for session storage
- Express middleware for CORS and JSON parsing

## Deployment Strategy

### Development Mode
- Vite dev server for frontend with HMR
- tsx for running TypeScript server code
- File watching for automatic reloads
- Replit-specific development banner and cartographer integration

### Production Build
- Vite builds optimized frontend bundle to `dist/public`
- ESBuild bundles server code to `dist/index.js`
- Environment variables for database connection
- Single command deployment with `npm start`

### Environment Configuration
- Separate build and start scripts
- Database URL configuration through environment variables
- Static file serving in production mode
- Error handling and logging middleware

The application uses a mock data approach for development, allowing full functionality demonstration without requiring actual external API integrations. All user interactions are simulated with realistic delays and responses to provide an authentic user experience.