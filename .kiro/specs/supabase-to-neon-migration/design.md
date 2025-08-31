# Design Document

## Overview

This design outlines the architecture for a modern web analytics platform built from scratch using Next.js 15, Neon PostgreSQL, and NextAuth.js. The platform will provide website owners with comprehensive analytics insights through a clean, performant SaaS interface.

The system follows a monorepo architecture with shared components and configurations, enabling scalable development and consistent user experience across the platform.

## Architecture

### High-Level Architecture

```mermaid
graph TB
    subgraph "Client Layer"
        A[Landing Page] --> B[Authentication]
        B --> C[Dashboard]
        C --> D[Analytics Views]
    end
    
    subgraph "API Layer"
        E[NextAuth.js] --> F[Session Management]
        G[Tracking API] --> H[Data Validation]
        I[Analytics API] --> J[Query Engine]
    end
    
    subgraph "Data Layer"
        K[Neon PostgreSQL]
        L[Connection Pool]
        M[Drizzle ORM]
    end
    
    subgraph "External Services"
        N[Google OAuth]
        O[Website Tracking Script]
    end
    
    A --> E
    B --> N
    G --> M
    I --> M
    M --> L
    L --> K
    O --> G
```

### Technology Stack

- **Frontend**: Next.js 15 with App Router, TypeScript, Tailwind CSS
- **Database**: Neon PostgreSQL with connection pooling
- **ORM**: Drizzle ORM for type-safe database operations
- **Authentication**: NextAuth.js with Google OAuth provider
- **UI Components**: shadcn/ui component library
- **Package Manager**: pnpm with Turborepo monorepo
- **Deployment**: Vercel (recommended) with environment variable management

## Components and Interfaces

### Database Schema

```sql
-- Users table for authentication and profile data
CREATE TABLE users (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  email VARCHAR(255) UNIQUE NOT NULL,
  name VARCHAR(255),
  image TEXT,
  google_id VARCHAR(255) UNIQUE,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Websites table for tracking multiple sites per user
CREATE TABLE websites (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  name VARCHAR(255) NOT NULL,
  domain VARCHAR(255) NOT NULL,
  tracking_id VARCHAR(50) UNIQUE NOT NULL,
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
  updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Visits table for storing analytics data
CREATE TABLE visits (
  id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
  website_id UUID NOT NULL REFERENCES websites(id) ON DELETE CASCADE,
  visitor_id VARCHAR(255), -- Anonymous visitor identifier
  page_url TEXT NOT NULL,
  referrer TEXT,
  user_agent TEXT,
  ip_address INET,
  country VARCHAR(2),
  city VARCHAR(100),
  device_type VARCHAR(50),
  browser VARCHAR(50),
  os VARCHAR(50),
  created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes for performance
CREATE INDEX idx_visits_website_id ON visits(website_id);
CREATE INDEX idx_visits_created_at ON visits(created_at);
CREATE INDEX idx_visits_page_url ON visits(page_url);
CREATE INDEX idx_websites_user_id ON websites(user_id);
CREATE INDEX idx_websites_tracking_id ON websites(tracking_id);
```

### Core Interfaces

```typescript
// Database types
export interface User {
  id: string;
  email: string;
  name?: string;
  image?: string;
  googleId?: string;
  createdAt: Date;
  updatedAt: Date;
}

export interface Website {
  id: string;
  userId: string;
  name: string;
  domain: string;
  trackingId: string;
  createdAt: Date;
  updatedAt: Date;
}

export interface Visit {
  id: string;
  websiteId: string;
  visitorId?: string;
  pageUrl: string;
  referrer?: string;
  userAgent?: string;
  ipAddress?: string;
  country?: string;
  city?: string;
  deviceType?: string;
  browser?: string;
  os?: string;
  createdAt: Date;
}

// API interfaces
export interface TrackingRequest {
  trackingId: string;
  pageUrl: string;
  referrer?: string;
  visitorId?: string;
}

export interface AnalyticsResponse {
  totalVisits: number;
  uniqueVisitors: number;
  topPages: Array<{ url: string; visits: number }>;
  referrers: Array<{ source: string; visits: number }>;
  dailyVisits: Array<{ date: string; visits: number }>;
}
```

### Application Structure

```
apps/
├── web/                          # Main Next.js application
│   ├── app/
│   │   ├── (auth)/
│   │   │   ├── login/
│   │   │   └── onboarding/
│   │   ├── dashboard/
│   │   │   ├── analytics/
│   │   │   ├── settings/
│   │   │   └── websites/
│   │   ├── api/
│   │   │   ├── auth/             # NextAuth.js routes
│   │   │   ├── track/            # Analytics tracking endpoint
│   │   │   └── analytics/        # Analytics data API
│   │   ├── components/
│   │   │   ├── ui/               # Shared UI components
│   │   │   ├── analytics/        # Analytics-specific components
│   │   │   └── marketing/        # Landing page components
│   │   └── lib/
│   │       ├── db/               # Database connection and queries
│   │       ├── auth/             # Authentication configuration
│   │       └── utils/            # Utility functions
│   └── public/
│       └── tracking.js           # Client-side tracking script
packages/
├── ui/                           # Shared UI component library
├── database/                     # Database schema and migrations
└── typescript-config/            # Shared TypeScript configuration
```

## Data Models

### User Management

The user model integrates with NextAuth.js to handle Google OAuth authentication. User sessions are managed through NextAuth.js with database persistence for user profiles and preferences.

### Website Tracking

Each user can register multiple websites for tracking. Each website receives a unique tracking ID that's used in the client-side tracking script. The tracking ID serves as the primary identifier for associating visits with specific websites.

### Analytics Data

Visit data is stored with comprehensive metadata including:
- Page information (URL, referrer)
- Visitor information (anonymous ID, IP geolocation)
- Technical details (user agent, device type, browser, OS)
- Temporal data (timestamp for trend analysis)

### Data Aggregation Strategy

Analytics queries will use PostgreSQL's built-in aggregation functions with proper indexing:
- Daily/weekly/monthly visit counts using date truncation
- Unique visitor counts using DISTINCT operations
- Top pages and referrers using GROUP BY with ORDER BY
- Geographic data aggregation for visitor location insights

## Error Handling

### Database Error Handling

```typescript
// Connection error handling with retry logic
export async function withRetry<T>(
  operation: () => Promise<T>,
  maxRetries: number = 3
): Promise<T> {
  for (let attempt = 1; attempt <= maxRetries; attempt++) {
    try {
      return await operation();
    } catch (error) {
      if (attempt === maxRetries) throw error;
      
      const delay = Math.pow(2, attempt) * 1000; // Exponential backoff
      await new Promise(resolve => setTimeout(resolve, delay));
    }
  }
  throw new Error('Max retries exceeded');
}
```

### API Error Responses

```typescript
export interface ApiError {
  error: string;
  message: string;
  statusCode: number;
  timestamp: string;
}

// Standardized error handling middleware
export function handleApiError(error: unknown): ApiError {
  if (error instanceof DatabaseError) {
    return {
      error: 'DATABASE_ERROR',
      message: 'A database error occurred',
      statusCode: 500,
      timestamp: new Date().toISOString()
    };
  }
  
  // Handle other error types...
}
```

### Client-Side Error Boundaries

React Error Boundaries will be implemented to catch and handle component errors gracefully, with fallback UI components for critical sections like the dashboard and analytics views.

## Testing Strategy

### Unit Testing

- **Database Operations**: Test all CRUD operations with mock data
- **API Endpoints**: Test request/response handling and validation
- **Utility Functions**: Test data processing and formatting functions
- **Components**: Test UI component rendering and user interactions

### Integration Testing

- **Authentication Flow**: Test complete OAuth flow with NextAuth.js
- **Tracking Pipeline**: Test end-to-end visit tracking from script to database
- **Analytics Queries**: Test complex aggregation queries with sample data
- **API Integration**: Test API endpoints with real database connections

### Performance Testing

- **Database Query Performance**: Benchmark analytics queries with large datasets
- **Tracking Endpoint Load**: Test concurrent tracking requests
- **Dashboard Loading**: Test dashboard performance with various data sizes
- **Connection Pool Management**: Test database connection handling under load

### Testing Tools

- **Jest**: Unit and integration testing framework
- **React Testing Library**: Component testing
- **Playwright**: End-to-end testing for critical user flows
- **Artillery**: Load testing for tracking endpoints

## Security Considerations

### Authentication Security

- NextAuth.js handles OAuth flow securely with CSRF protection
- Session tokens are stored securely with proper expiration
- Database queries use parameterized statements to prevent SQL injection

### Data Privacy

- IP addresses are hashed for privacy compliance
- Visitor IDs are anonymous and not tied to personal information
- GDPR compliance through data retention policies and deletion capabilities

### API Security

- Rate limiting on tracking endpoints to prevent abuse
- Input validation and sanitization for all API endpoints
- CORS configuration to restrict tracking script usage to authorized domains

## Performance Optimization

### Database Optimization

- Strategic indexing on frequently queried columns
- Connection pooling to handle concurrent requests efficiently
- Query optimization using EXPLAIN ANALYZE for complex analytics queries
- Partitioning for large visit tables based on date ranges

### Caching Strategy

- Redis caching for frequently accessed analytics data
- Next.js static generation for marketing pages
- API response caching with appropriate TTL values
- Client-side caching for dashboard data with SWR

### Monitoring and Observability

- Database query performance monitoring
- API endpoint response time tracking
- Error rate monitoring and alerting
- User experience metrics tracking