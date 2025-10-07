# FoodLens Fullstack Architecture Document

<!-- Powered by BMAD™ Core -->
**Version:** 1.0
**Date:** 2025-10-07
**Author:** BMAD Architect Team
**Project:** FoodLens - Analizador Nutricional por Imagen

## Introduction

This document outlines the complete fullstack architecture for FoodLens, including backend systems, frontend implementation, and their integration. It serves as the single source of truth for AI-driven development, ensuring consistency across the entire technology stack.

This unified approach combines what would traditionally be separate backend and frontend architecture documents, streamlining the development process for modern fullstack applications where these concerns are increasingly intertwined.

### Starter Template or Existing Project
**Status:** N/A - Greenfield project

No existing starter templates or codebases are being used. This is a new greenfield project designed from scratch based on the PRD requirements.

### Change Log
| Date | Version | Description | Author |
|------|---------|-------------|--------|
| 2025-10-07 | 1.0 | Initial architecture document creation | BMAD Architect Team |

## High Level Architecture

### Technical Summary

FoodLens implements a serverless first architecture using Google Cloud Run for backend services and Cloudflare R2 for image storage. The system combines React-based PWA frontend with FastAPI backend and YOLOv8 ML inference, all designed to minimize operational costs while maintaining performance targets. The architecture prioritizes rapid scalability, cost efficiency, and mobile-first user experience, achieving the PRD's goal of sub-8-second analysis times while staying within free-tier limits.

### Platform and Infrastructure Choice

**Platform:** Google Cloud Platform (Primary) + Cloudflare (CDN/Storage)
**Key Services:** Cloud Run (Backend API), Cloud Run (ML Inference), Neon (PostgreSQL), Cloudflare R2 (Storage), Supabase (Authentication), Vercel/Netlify (Frontend Hosting)
**Deployment Host and Regions:**
- Primary: us-central1 (Iowa) - Cost optimization and good latency for US users
- Secondary: europe-west1 (Belgium) - For European users expansion

**Rationale:** Google Cloud Run provides the best balance of serverless benefits, ML integration, and cost control for FoodLens's specific requirements. The platform's pay-per-request model and automatic scaling to zero align perfectly with the MVP budget constraints of $0-5/month.

### Repository Structure

**Structure:** Monorepo
**Monorepo Tool:** npm workspaces (simple and lightweight)
**Package Organization:**
- apps/web (Frontend PWA)
- apps/api (FastAPI backend)
- apps/ml (YOLOv8 inference service)
- packages/shared (Types and utilities)
- packages/config (Shared configuration)

**Rationale:** Monorepo approach simplifies development by sharing types between frontend/backend, enabling unified CI/CD, and reducing deployment complexity. npm workspaces provides sufficient tooling without the overhead of more complex solutions like Nx.

### High Level Architecture Diagram

```mermaid
graph TB
    User[Mobile User] --> Browser[PWA Browser]
    Browser --> CDN[Cloudflare CDN]
    CDN --> Frontend[Frontend App - React]
    Frontend --> API[Backend API - FastAPI]
    Frontend --> Auth[Supabase Auth]

    API --> DB[(PostgreSQL - Neon)]
    API --> Storage[Cloudflare R2]
    API --> ML[ML Service - YOLOv8]

    ML --> Storage
    API --> FDC[FoodData Central API]

    subgraph "Google Cloud Platform"
        API
        ML
    end

    subgraph "Infrastructure"
        Auth
        DB
        Storage
    end
```

### Architectural Patterns

- **Serverless Architecture:** Functions that scale to zero - _Rationale:_ Optimal cost control for MVP with unpredictable usage patterns
- **Component-Based UI:** Reusable React components with TypeScript - _Rationale:_ Maintainability and type safety across the nutritional analysis interface_
- **Repository Pattern:** Abstract data access with SQLModel - _Rationale:_ Enables testing and future database migration flexibility_
- **API Gateway Pattern:** Single FastAPI entry point - _Rationale:_ Centralized auth, rate limiting, and monitoring for all ML operations_
- **Event-Driven Processing:** Async image analysis workflow - _Rationale:_ Non-blocking user experience during ML inference_
- **Progressive Web App:** Mobile-first responsive design - _Rationale:_ Cross-platform compatibility without app store deployment_

## Tech Stack

### Technology Stack Table

| Category | Technology | Version | Purpose | Rationale |
|----------|------------|---------|---------|-----------|
| Frontend Language | TypeScript | 5.2+ | Type-safe frontend development | Prevents runtime errors in critical nutritional calculations |
| Frontend Framework | React | 18.2+ | UI framework and component system | Mature ecosystem, excellent PWA support |
| UI Component Library | Headless UI | 1.7+ | Unstyled accessible components | Complete design freedom with accessibility built-in |
| State Management | React Query | 4.32+ | Server state management | Optimized API caching and sync for nutritional data |
| Backend Language | Python | 3.11+ | Backend development language | Excellent ML ecosystem, async support |
| Backend Framework | FastAPI | 0.104+ | API framework with automatic docs | High performance, great for ML APIs |
| API Style | REST | OpenAPI 3.0 | Standard REST API | Simple, well-understood, excellent tooling |
| Database | PostgreSQL | 15+ | Primary data storage | Serverless option (Neon) with full SQL support |
| Cache | Redis | 7+ | Caching layer for FDC lookups | Reduces external API calls and improves response times |
| File Storage | Cloudflare R2 | S3 API | Image storage with CDN | S3-compatible, cost-effective, built-in CDN |
| Authentication | Supabase Auth | Latest | User authentication and management | JWT-based, social logins, free tier generous |
| Frontend Testing | Vitest | 1.0+ | Unit testing for React components | Fast, modern, excellent TypeScript support |
| Backend Testing | Pytest | 7.4+ | Python testing framework | Comprehensive testing with async support |
| E2E Testing | Playwright | 1.40+ | End-to-end testing | Cross-browser testing including mobile emulation |
| Build Tool | Vite | 5.0+ | Frontend build tool | Fast HMR, optimized production builds |
| Bundler | Vite | 5.0+ | Frontend bundling | Integrated with build tool for consistency |
| IaC Tool | Terraform | 1.6+ | Infrastructure as Code | Reproducible deployments across environments |
| CI/CD | GitHub Actions | Latest | Continuous integration and deployment | Free tier generous, excellent ecosystem |
| Monitoring | Google Cloud Logging | Latest | Application monitoring | Native integration with Cloud Run |
| Logging | Python logging + Winston | Latest | Structured logging | Consistent log format across services |
| CSS Framework | Tailwind CSS | 3.3+ | Utility-first CSS | Rapid UI development with consistent design system |

## Data Models

### User

**Purpose:** Represents user accounts and authentication information

**Key Attributes:**
- id: UUID - Primary user identifier
- email: string - User email address for login
- created_at: datetime - Account creation timestamp
- updated_at: datetime - Last account modification
- preferences: JSON - User preferences (units, dietary restrictions)

#### TypeScript Interface
```typescript
interface User {
  id: string;
  email: string;
  createdAt: Date;
  updatedAt: Date;
  preferences: {
    units: 'metric' | 'imperial';
    dietaryRestrictions: string[];
    language: string;
  };
}
```

#### Relationships
- One-to-many with Analysis (user analyses)
- One-to-one with UserProfile (extended profile data)

### Food

**Purpose:** Nutritional information for food items from FDC database

**Key Attributes:**
- id: UUID - Primary food identifier
- fdc_id: integer - USDA FoodData Central ID
- name: string - Food name
- description: string - Detailed food description
- category: string - Food category (fruits, proteins, etc.)

#### TypeScript Interface
```typescript
interface Food {
  id: string;
  fdcId: number;
  name: string;
  description: string;
  category: string;
  nutrients: {
    calories: number; // per 100g
    protein: number; // g per 100g
    carbohydrates: number; // g per 100g
    fat: number; // g per 100g
    fiber: number; // g per 100g
  };
}
```

#### Relationships
- Many-to-many with Analysis (foods in analysis)
- One-to-many with FoodAlias (alternative names)

### Analysis

**Purpose:** Core entity representing nutritional analysis of user images

**Key Attributes:**
- id: UUID - Primary analysis identifier
- user_id: UUID - Foreign key to user
- image_key: string - Storage key for original image
- status: string - Analysis status (pending, processed, needs_review)
- created_at: datetime - Analysis creation timestamp
- total_calories: number - Total calories in analysis
- total_macros: JSON - Total macronutrients

#### TypeScript Interface
```typescript
interface Analysis {
  id: string;
  userId: string;
  imageKey: string;
  status: 'pending' | 'processed' | 'needs_review' | 'failed';
  createdAt: Date;
  totalCalories: number;
  totalMacros: {
    protein: number;
    carbohydrates: number;
    fat: number;
    fiber: number;
  };
  detections: Detection[];
}
```

#### Relationships
- Many-to-one with User (analysis belongs to user)
- One-to-many with Detection (detected foods in analysis)
- One-to-many with Correction (user corrections)

### Detection

**Purpose:** Individual food detection within an analysis

**Key Attributes:**
- id: UUID - Primary detection identifier
- analysis_id: UUID - Foreign key to analysis
- food_id: UUID - Foreign key to food
- confidence: float - ML detection confidence score
- bbox: JSON - Bounding box coordinates
- estimated_grams: float - Initial ML portion estimate
- confirmed_grams: float - User confirmed portion size

#### TypeScript Interface
```typescript
interface Detection {
  id: string;
  analysisId: string;
  foodId: string;
  confidence: number; // 0-1 confidence score
  bbox: {
    x: number;
    y: number;
    width: number;
    height: number;
  };
  estimatedGrams: number;
  confirmedGrams: number;
  food?: Food; // Populated from food_id
}
```

#### Relationships
- Many-to-one with Analysis (detection belongs to analysis)
- Many-to-one with Food (detected food reference)

## API Specification

### REST API Specification

```yaml
openapi: 3.0.0
info:
  title: FoodLens API
  version: 1.0.0
  description: Nutritional analysis API for FoodLens application
servers:
  - url: https://api.foodlens.app/v1
    description: Production server
  - url: https://api-staging.foodlens.app/v1
    description: Staging server

paths:
  /images/presign:
    post:
      summary: Get presigned URL for image upload
      security:
        - bearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                filename:
                  type: string
                  description: Original filename
                contentType:
                  type: string
                  description: Image content type
      responses:
        '200':
          description: Presigned URL generated
          content:
            application/json:
              schema:
                type: object
                properties:
                  uploadUrl:
                    type: string
                    description: Presigned upload URL
                  imageKey:
                    type: string
                    description: Storage key for the image

  /analyze:
    post:
      summary: Start image analysis
      security:
        - bearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                imageKey:
                  type: string
                  description: Storage key of uploaded image
      responses:
        '202':
          description: Analysis started
          content:
            application/json:
              schema:
                type: object
                properties:
                  analysisId:
                    type: string
                  status:
                    type: string
                    enum: [pending, processing]

  /analyses/{id}:
    get:
      summary: Get analysis details
      security:
        - bearerAuth: []
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Analysis details
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Analysis'

  /analyses/{id}/confirm:
    post:
      summary: Confirm analysis with user corrections
      security:
        - bearerAuth: []
      parameters:
        - name: id
          in: path
          required: true
          schema:
            type: string
      requestBody:
        required: true
        content:
          application/json:
            schema:
              type: object
              properties:
                detections:
                  type: array
                  items:
                    type: object
                    properties:
                      detectionId:
                        type: string
                      foodId:
                        type: string
                      confirmedGrams:
                        type: number
      responses:
        '200':
          description: Analysis confirmed
          content:
            application/json:
              schema:
                type: object
                properties:
                  analysis:
                    $ref: '#/components/schemas/Analysis'

  /foods/search:
    get:
      summary: Search foods database
      security:
        - bearerAuth: []
      parameters:
        - name: q
          in: query
          required: true
          schema:
            type: string
          description: Search query
        - name: limit
          in: query
          schema:
            type: integer
            default: 10
          description: Maximum results
      responses:
        '200':
          description: Search results
          content:
            application/json:
              schema:
                type: object
                properties:
                  foods:
                    type: array
                    items:
                      $ref: '#/components/schemas/Food'

components:
  schemas:
    User:
      type: object
      properties:
        id:
          type: string
        email:
          type: string
        createdAt:
          type: string
          format: date-time
        preferences:
          type: object

    Food:
      type: object
      properties:
        id:
          type: string
        name:
          type: string
        description:
          type: string
        category:
          type: string
        nutrients:
          type: object
          properties:
            calories:
              type: number
            protein:
              type: number
            carbohydrates:
              type: number
            fat:
              type: number
            fiber:
              type: number

    Detection:
      type: object
      properties:
        id:
          type: string
        foodId:
          type: string
        confidence:
          type: number
        bbox:
          type: object
          properties:
            x:
              type: number
            y:
              type: number
            width:
              type: number
            height:
              type: number
        estimatedGrams:
          type: number
        confirmedGrams:
          type: number
        food:
          $ref: '#/components/schemas/Food'

    Analysis:
      type: object
      properties:
        id:
          type: string
        userId:
          type: string
        imageKey:
          type: string
        status:
          type: string
          enum: [pending, processing, processed, needs_review, failed]
        createdAt:
          type: string
          format: date-time
        totalCalories:
          type: number
        totalMacros:
          type: object
          properties:
            protein:
              type: number
            carbohydrates:
              type: number
            fat:
              type: number
            fiber:
              type: number
        detections:
          type: array
          items:
            $ref: '#/components/schemas/Detection'

  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
```

## Components

### Frontend Application

**Responsibility:** Progressive Web App providing mobile-first nutritional analysis interface

**Key Interfaces:**
- Camera capture component with WebP compression
- Image upload with presigned URL handling
- Analysis status tracking with real-time updates
- Interactive confirmation interface with visual overlays
- Results display with nutritional breakdowns

**Dependencies:** React Query for API state, Tailwind for styling, Supabase for auth

**Technology Stack:** React 18+, TypeScript 5.2+, Vite 5.0+, Tailwind CSS 3.3+

### Backend API Service

**Responsibility:** REST API server handling authentication, image processing coordination, and data persistence

**Key Interfaces:**
- /images/presign - Generate secure upload URLs
- /analyze - Start ML analysis workflow
- /analyses/{id} - Retrieve analysis results
- /analyses/{id}/confirm - Process user corrections
- /foods/search - Food database search

**Dependencies:** PostgreSQL for data, Supabase for auth, Cloudflare R2 for storage

**Technology Stack:** FastAPI 0.104+, Python 3.11+, SQLModel 0.0+, Pydantic 2.0+

### ML Inference Service

**Responsibility:** Computer vision service for food detection and portion estimation

**Key Interfaces:**
- Image preprocessing and resizing
- YOLOv8n inference for food detection
- Heuristic portion estimation algorithms
- Confidence scoring and filtering

**Dependencies:** Ultralytics YOLOv8, OpenCV, NumPy

**Technology Stack:** Python 3.11+, Ultralytics 8.0+, OpenCV-Python 4.8+, Cloud Run deployment

### Image Storage Service

**Responsibility:** Secure image storage with automatic expiration and CDN delivery

**Key Interfaces:**
- Presigned URL generation for uploads
- Automatic image compression and optimization
- 48-hour expiration policies
- CDN integration for fast delivery

**Dependencies:** Cloudflare R2 S3-compatible storage

**Technology Stack:** Cloudflare R2, automatic CDN integration

### Authentication Service

**Responsibility:** User authentication and session management

**Key Interfaces:**
- Email/password authentication
- Social login providers (Google, Apple)
- JWT token generation and validation
- User profile management

**Dependencies:** Supabase Auth platform

**Technology Stack:** Supabase Auth, JWT tokens, secure cookie storage

### Component Diagrams

```mermaid
graph TB
    subgraph "Frontend Layer"
        UI[React Components]
        State[React Query State]
        AuthClient[Supabase Client]
    end

    subgraph "API Layer"
        API[FastAPI Server]
        AuthMW[Auth Middleware]
        CORS[CORS Middleware]
    end

    subgraph "Service Layer"
        ImageSvc[Image Service]
        AnalysisSvc[Analysis Service]
        FoodSvc[Food Service]
        UserSvc[User Service]
    end

    subgraph "Data Layer"
        DB[(PostgreSQL)]
        Storage[R2 Storage]
        FDC[FDC API]
    end

    subgraph "ML Layer"
        ML[YOLOv8 Service]
        Model[YOLOv8n Model]
    end

    UI --> State
    UI --> AuthClient
    State --> API
    AuthClient --> API

    API --> AuthMW
    API --> CORS
    API --> ImageSvc
    API --> AnalysisSvc
    API --> FoodSvc
    API --> UserSvc

    ImageSvc --> Storage
    AnalysisSvc --> ML
    FoodSvc --> FDC
    UserSvc --> DB
    AnalysisSvc --> DB

    ML --> Model
```

## External APIs

### FoodData Central API

- **Purpose:** USDA nutritional database for food information
- **Documentation:** https://fdc.nal.usda.gov/api-guide.html
- **Base URL(s):** https://api.nal.usda.gov/fdc/v1/
- **Authentication:** API Key required
- **Rate Limits:** 1,000 requests per hour

**Key Endpoints Used:**
- `GET /foods/search` - Search foods by name or description
- `GET /foods/{fdcId}` - Get detailed nutritional information

**Integration Notes:**
- Cache all responses for 24 hours to minimize API calls
- Store nutritional data locally for frequently accessed foods
- Handle API rate limits gracefully with exponential backoff

### Supabase Authentication API

- **Purpose:** User authentication and authorization
- **Documentation:** https://supabase.com/docs/guides/auth
- **Base URL(s):** https://project-id.supabase.co/auth/v1/
- **Authentication:** API Key + JWT tokens
- **Rate Limits:** Generous free tier, suitable for MVP

**Key Endpoints Used:**
- `POST /signup` - User registration
- `POST /token?grant_type=password` - Email/password login
- `POST /token?grant_type=provider_name` - Social login
- `GET /user` - Get current user info

**Integration Notes:**
- Store JWT tokens securely in httpOnly cookies
- Implement automatic token refresh
- Handle social login redirects properly in PWA context

## Core Workflows

### Image Analysis Workflow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant API
    participant Storage
    participant ML
    participant DB

    User->>Frontend: Take/Select Photo
    Frontend->>Frontend: Compress to WebP 1024px
    Frontend->>API: POST /images/presign
    API->>Storage: Generate presigned URL
    Storage-->>API: Return presigned URL
    API-->>Frontend: Return upload URL + key

    Frontend->>Storage: Upload image (direct)
    Storage-->>Frontend: Upload confirmation
    Frontend->>API: POST /analyze {imageKey}
    API->>ML: Start async analysis

    ML->>Storage: Download image
    ML->>ML: YOLOv8 inference
    ML->>DB: Save detections
    ML-->>API: Analysis complete

    Frontend->>API: GET /analyses/{id} (polling)
    API-->>Frontend: Return analysis results
    Frontend->>User: Show confirmation UI
```

### User Authentication Flow

```mermaid
sequenceDiagram
    participant User
    participant Frontend
    participant Supabase
    participant API

    User->>Frontend: Login with email/password
    Frontend->>Supabase: POST /auth/v1/token
    Supabase-->>Frontend: JWT token + user info
    Frontend->>Frontend: Store token securely
    Frontend->>API: Request with Authorization header
    API->>API: Validate JWT token
    API-->>Frontend: Authenticated response
    Frontend->>User: Logged in state
```

## Database Schema

### SQL Schema

```sql
-- Users table
CREATE TABLE users (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    email VARCHAR(255) UNIQUE NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    preferences JSONB DEFAULT '{}',
    CONSTRAINT valid_email CHECK (email ~* '^[A-Za-z0-9._%+-]+@[A-Za-z0-9.-]+\.[A-Za-z]{2,}$')
);

-- Foods table (synced from FDC)
CREATE TABLE foods (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    fdc_id INTEGER UNIQUE NOT NULL,
    name VARCHAR(255) NOT NULL,
    description TEXT,
    category VARCHAR(100),
    calories_per_100g DECIMAL(8,2) NOT NULL,
    protein_per_100g DECIMAL(8,2) NOT NULL,
    carbs_per_100g DECIMAL(8,2) NOT NULL,
    fat_per_100g DECIMAL(8,2) NOT NULL,
    fiber_per_100g DECIMAL(8,2) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Food aliases for search optimization
CREATE TABLE food_aliases (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    food_id UUID NOT NULL REFERENCES foods(id) ON DELETE CASCADE,
    alias VARCHAR(255) NOT NULL,
    language VARCHAR(10) DEFAULT 'en',
    rank_weight INTEGER DEFAULT 1,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    UNIQUE(food_id, alias, language)
);

-- Analyses table
CREATE TABLE analyses (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    user_id UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    image_key VARCHAR(500) NOT NULL,
    status VARCHAR(50) NOT NULL DEFAULT 'pending',
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    updated_at TIMESTAMP WITH TIME ZONE DEFAULT NOW(),
    total_calories DECIMAL(10,2) DEFAULT 0,
    total_protein DECIMAL(8,2) DEFAULT 0,
    total_carbs DECIMAL(8,2) DEFAULT 0,
    total_fat DECIMAL(8,2) DEFAULT 0,
    total_fiber DECIMAL(8,2) DEFAULT 0,
    CONSTRAINT valid_status CHECK (status IN ('pending', 'processing', 'processed', 'needs_review', 'failed'))
);

-- Detections table (ML results)
CREATE TABLE detections (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    analysis_id UUID NOT NULL REFERENCES analyses(id) ON DELETE CASCADE,
    food_id UUID NOT NULL REFERENCES foods(id),
    confidence DECIMAL(4,3) NOT NULL CHECK (confidence >= 0 AND confidence <= 1),
    bbox_x INTEGER NOT NULL,
    bbox_y INTEGER NOT NULL,
    bbox_width INTEGER NOT NULL,
    bbox_height INTEGER NOT NULL,
    estimated_grams DECIMAL(8,2) NOT NULL,
    confirmed_grams DECIMAL(8,2),
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Corrections table (user feedback)
CREATE TABLE corrections (
    id UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    detection_id UUID NOT NULL REFERENCES detections(id) ON DELETE CASCADE,
    original_food_id UUID REFERENCES foods(id),
    corrected_food_id UUID NOT NULL REFERENCES foods(id),
    original_grams DECIMAL(8,2),
    corrected_grams DECIMAL(8,2) NOT NULL,
    created_at TIMESTAMP WITH TIME ZONE DEFAULT NOW()
);

-- Indexes for performance
CREATE INDEX idx_analyses_user_id_created_at ON analyses(user_id, created_at DESC);
CREATE INDEX idx_detections_analysis_id ON detections(analysis_id);
CREATE INDEX idx_food_aliases_alias ON food_aliases(alias);
CREATE INDEX idx_foods_name ON foods USING gin(to_tsvector('english', name));
CREATE INDEX idx_foods_category ON foods(category);

-- Updated at trigger
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = NOW();
    RETURN NEW;
END;
$$ language 'plpgsql';

CREATE TRIGGER update_users_updated_at BEFORE UPDATE ON users
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_foods_updated_at BEFORE UPDATE ON foods
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER update_analyses_updated_at BEFORE UPDATE ON analyses
    FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

## Frontend Architecture

### Component Architecture

#### Component Organization
```
src/
├── components/
│   ├── ui/                 # Base UI components (Button, Input, etc.)
│   ├── layout/             # Layout components (Header, Sidebar, etc.)
│   ├── camera/             # Camera capture components
│   ├── analysis/           # Analysis workflow components
│   ├── results/            # Results display components
│   └── auth/               # Authentication components
├── pages/                  # Page components and routes
├── hooks/                  # Custom React hooks
├── services/               # API client services
├── stores/                 # React Query state management
├── utils/                  # Frontend utilities
├── types/                  # TypeScript type definitions
└── styles/                 # Global styles and themes
```

#### Component Template
```typescript
// components/analysis/AnalysisConfirmation.tsx
import React from 'react';
import { Detection } from '@foodlens/shared/types';

interface AnalysisConfirmationProps {
  detections: Detection[];
  onConfirm: (confirmedDetections: Detection[]) => void;
  onCorrection: (detectionId: string, correction: any) => void;
}

export const AnalysisConfirmation: React.FC<AnalysisConfirmationProps> = ({
  detections,
  onConfirm,
  onCorrection,
}) => {
  // Component implementation
  return (
    <div className="analysis-confirmation">
      {/* UI for confirming/correcting detections */}
    </div>
  );
};
```

### State Management Architecture

#### State Structure
```typescript
// stores/queryClient.ts
import { QueryClient } from '@tanstack/react-query';

export const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000, // 5 minutes
      cacheTime: 10 * 60 * 1000, // 10 minutes
      retry: 3,
    },
  },
});

// stores/useAuthStore.ts
import { create } from 'zustand';
import { User } from '@foodlens/shared/types';

interface AuthState {
  user: User | null;
  isAuthenticated: boolean;
  login: (email: string, password: string) => Promise<void>;
  logout: () => void;
}
```

#### State Management Patterns
- **Server State:** React Query for API calls, caching, and synchronization
- **Client State:** Zustand for local state (auth, UI state)
- **Form State:** React Hook Form for form management and validation
- **Error State:** Error boundaries with Sentry integration
- **Loading State:** React Suspense with loading components

### Routing Architecture

#### Route Organization
```
src/pages/
├── index.tsx               # Home page (camera)
├── auth/
│   ├── login.tsx         # Login page
│   └── register.tsx      # Registration page
├── analysis/
│   ├── [id].tsx          # Analysis results page
│   └── confirm.tsx       # Confirmation page
├── history/
│   └── index.tsx         # User history page
├── profile/
│   └── index.tsx         # User profile page
└── NotFound.tsx          # 404 page
```

#### Protected Route Pattern
```typescript
// components/auth/ProtectedRoute.tsx
import { useAuth } from '../hooks/useAuth';
import { Navigate } from 'react-router-dom';

interface ProtectedRouteProps {
  children: React.ReactNode;
}

export const ProtectedRoute: React.FC<ProtectedRouteProps> = ({ children }) => {
  const { isAuthenticated, isLoading } = useAuth();

  if (isLoading) {
    return <div>Loading...</div>;
  }

  if (!isAuthenticated) {
    return <Navigate to="/auth/login" replace />;
  }

  return <>{children}</>;
};
```

### Frontend Services Layer

#### API Client Setup
```typescript
// services/apiClient.ts
import { createClient } from '@supabase/supabase-js';
import { supabaseUrl, supabaseAnonKey } from '../config/environment';

const supabase = createClient(supabaseUrl, supabaseAnonKey);

// HTTP client for API calls
export const apiClient = {
  get: async <T>(url: string, options?: RequestInit): Promise<T> => {
    const { data: { session } } = await supabase.auth.getSession();

    const response = await fetch(`/api/v1${url}`, {
      headers: {
        'Content-Type': 'application/json',
        Authorization: `Bearer ${session?.access_token}`,
        ...options?.headers,
      },
      ...options,
    });

    if (!response.ok) {
      throw new Error(`API Error: ${response.statusText}`);
    }

    return response.json();
  },

  post: async <T>(url: string, data?: any, options?: RequestInit): Promise<T> => {
    const { data: { session } } = await supabase.auth.getSession();

    const response = await fetch(`/api/v1${url}`, {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
        Authorization: `Bearer ${session?.access_token}`,
        ...options?.headers,
      },
      body: JSON.stringify(data),
      ...options,
    });

    if (!response.ok) {
      throw new Error(`API Error: ${response.statusText}`);
    }

    return response.json();
  },
};
```

#### Service Example
```typescript
// services/analysisService.ts
import { apiClient } from './apiClient';
import { Analysis, CreateAnalysisRequest } from '@foodlens/shared/types';

export const analysisService = {
  create: async (request: CreateAnalysisRequest): Promise<Analysis> => {
    return apiClient.post('/analyze', request);
  },

  getById: async (id: string): Promise<Analysis> => {
    return apiClient.get(`/analyses/${id}`);
  },

  confirm: async (id: string, detections: any[]): Promise<Analysis> => {
    return apiClient.post(`/analyses/${id}/confirm`, { detections });
  },

  getUserHistory: async (limit = 20): Promise<Analysis[]> => {
    return apiClient.get(`/analyses?limit=${limit}`);
  },
};
```

## Backend Architecture

### Service Architecture

#### Function Organization
```
src/
├── main.py                # FastAPI application entry point
├── api/
│   ├── routes/            # API route definitions
│   │   ├── auth.py        # Authentication routes
│   │   ├── images.py      # Image upload routes
│   │   ├── analyses.py    # Analysis routes
│   │   └── foods.py       # Food search routes
│   ├── dependencies.py    # FastAPI dependencies
│   └── middleware.py      # Custom middleware
├── services/
│   ├── auth_service.py    # Authentication logic
│   ├── image_service.py   # Image processing
│   ├── analysis_service.py # Analysis workflow
│   └── food_service.py    # Food data management
├── models/
│   ├── database.py        # Database models
│   └── schemas.py         # Pydantic schemas
├── utils/
│   ├── storage.py         # Storage utilities
│   ├── ml_client.py       # ML service client
│   └── config.py          # Configuration
└── tests/
    ├── unit/              # Unit tests
    ├── integration/       # Integration tests
    └── conftest.py        # Test configuration
```

#### Function Template
```python
# api/routes/analyses.py
from fastapi import APIRouter, Depends, HTTPException
from sqlalchemy.orm import Session
from api.dependencies import get_current_user, get_db
from services.analysis_service import AnalysisService
from models.schemas import AnalysisCreate, AnalysisResponse

router = APIRouter(prefix="/analyses", tags=["analyses"])

@router.post("/", response_model=AnalysisResponse)
async def create_analysis(
    analysis_data: AnalysisCreate,
    current_user: User = Depends(get_current_user),
    db: Session = Depends(get_db)
):
    """Create a new nutritional analysis"""
    service = AnalysisService(db)
    return await service.create_analysis(analysis_data, current_user.id)
```

### Database Architecture

#### Schema Design
```python
# models/database.py
from sqlalchemy import Column, String, DateTime, Integer, Float, JSON, ForeignKey
from sqlalchemy.dialects.postgresql import UUID
from sqlalchemy.ext.declarative import declarative_base
from sqlalchemy.orm import relationship
from sqlalchemy.sql import func
import uuid

Base = declarative_base()

class User(Base):
    __tablename__ = "users"

    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    email = Column(String(255), unique=True, nullable=False)
    created_at = Column(DateTime(timezone=True), server_default=func.now())
    updated_at = Column(DateTime(timezone=True), onupdate=func.now())
    preferences = Column(JSON, default={})

    analyses = relationship("Analysis", back_populates="user")

class Analysis(Base):
    __tablename__ = "analyses"

    id = Column(UUID(as_uuid=True), primary_key=True, default=uuid.uuid4)
    user_id = Column(UUID(as_uuid=True), ForeignKey("users.id"), nullable=False)
    image_key = Column(String(500), nullable=False)
    status = Column(String(50), nullable=False, default="pending")
    created_at = Column(DateTime(timezone=True), server_default=func.now())
    updated_at = Column(DateTime(timezone=True), onupdate=func.now())
    total_calories = Column(Float, default=0)
    total_protein = Column(Float, default=0)
    total_carbs = Column(Float, default=0)
    total_fat = Column(Float, default=0)
    total_fiber = Column(Float, default=0)

    user = relationship("User", back_populates="analyses")
    detections = relationship("Detection", back_populates="analysis")
```

#### Data Access Layer
```python
# services/analysis_service.py
from sqlalchemy.orm import Session
from models.database import Analysis, Detection
from models.schemas import AnalysisCreate, AnalysisResponse
from utils.ml_client import MLClient
from utils.storage import StorageService
from typing import List

class AnalysisService:
    def __init__(self, db: Session):
        self.db = db

    async def create_analysis(
        self,
        analysis_data: AnalysisCreate,
        user_id: str
    ) -> Analysis:
        """Create new analysis and start ML processing"""
        analysis = Analysis(
            user_id=user_id,
            image_key=analysis_data.image_key,
            status="pending"
        )

        self.db.add(analysis)
        self.db.commit()
        self.db.refresh(analysis)

        # Start async ML processing
        ml_client = MLClient()
        await ml_client.process_image(analysis.id, analysis_data.image_key)

        return analysis

    def get_analysis(self, analysis_id: str, user_id: str) -> Analysis:
        """Get analysis by ID for specific user"""
        return (
            self.db.query(Analysis)
            .filter(
                Analysis.id == analysis_id,
                Analysis.user_id == user_id
            )
            .first()
        )
```

### Authentication and Authorization

#### Auth Flow
```mermaid
sequenceDiagram
    participant Client
    participant Frontend
    participant Supabase
    participant API

    Client->>Frontend: Login attempt
    Frontend->>Supabase: Authenticate with email/password
    Supabase-->>Frontend: JWT token + user data
    Frontend->>Frontend: Store JWT securely
    Frontend->>API: Request with Authorization header
    API->>API: Validate JWT signature
    API->>API: Check token expiration
    API-->>Frontend: Authenticated response
```

#### Middleware/Guards
```python
# api/dependencies.py
from fastapi import Depends, HTTPException, status
from fastapi.security import HTTPBearer, HTTPAuthorizationCredentials
from supabase import create_client, Client
from models.database import User
from sqlalchemy.orm import Session

security = HTTPBearer()
supabase: Client = create_client(
    os.getenv("SUPABASE_URL"),
    os.getenv("SUPABASE_ANON_KEY")
)

async def get_current_user(
    credentials: HTTPAuthorizationCredentials = Depends(security),
    db: Session = Depends(get_db)
) -> User:
    """Get current authenticated user from JWT token"""
    try:
        # Verify JWT token with Supabase
        user_data = supabase.auth.get_user(credentials.credentials)
        if not user_data.user:
            raise HTTPException(
                status_code=status.HTTP_401_UNAUTHORIZED,
                detail="Invalid authentication credentials"
            )

        # Get user from database
        user = db.query(User).filter(User.email == user_data.user.email).first()
        if not user:
            raise HTTPException(
                status_code=status.HTTP_401_UNAUTHORIZED,
                detail="User not found"
            )

        return user

    except Exception as e:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid authentication credentials"
        )
```

## Unified Project Structure

```
foodlens/
├── .github/                    # CI/CD workflows
│   └── workflows/
│       ├── ci.yaml            # Continuous integration
│       ├── deploy-frontend.yaml # Frontend deployment
│       └── deploy-backend.yaml  # Backend deployment
├── apps/                       # Application packages
│   ├── web/                    # Frontend PWA application
│   │   ├── src/
│   │   │   ├── components/     # React components
│   │   │   │   ├── ui/         # Base UI components
│   │   │   │   ├── camera/     # Camera components
│   │   │   │   ├── analysis/   # Analysis workflow
│   │   │   │   └── auth/       # Authentication
│   │   │   ├── pages/          # Page routes
│   │   │   ├── hooks/          # Custom React hooks
│   │   │   ├── services/       # API client services
│   │   │   ├── stores/         # State management
│   │   │   ├── styles/         # Tailwind styles
│   │   │   └── utils/          # Frontend utilities
│   │   ├── public/             # Static assets
│   │   ├── tests/              # Frontend tests
│   │   ├── package.json
│   │   ├── vite.config.ts
│   │   └── tailwind.config.js
│   ├── api/                    # Backend FastAPI application
│   │   ├── src/
│   │   │   ├── api/
│   │   │   │   ├── routes/     # API endpoints
│   │   │   │   ├── dependencies.py # FastAPI deps
│   │   │   │   └── middleware.py # Custom middleware
│   │   │   ├── services/       # Business logic
│   │   │   ├── models/         # Database models
│   │   │   ├── utils/          # Backend utilities
│   │   │   └── main.py         # FastAPI app entry
│   │   ├── tests/              # Backend tests
│   │   ├── requirements.txt
│   │   └── Dockerfile
│   └── ml/                     # ML inference service
│       ├── src/
│       │   ├── inference.py    # YOLOv8 inference
│       │   ├── preprocessing.py # Image preprocessing
│       │   └── models/         # Model management
│       ├── tests/
│       ├── requirements.txt
│       └── Dockerfile
├── packages/                   # Shared packages
│   ├── shared/                 # Shared types/utilities
│   │   ├── src/
│   │   │   ├── types/          # TypeScript interfaces
│   │   │   ├── constants/      # Shared constants
│   │   │   └── utils/          # Shared utilities
│   │   └── package.json
│   └── config/                 # Shared configuration
│       ├── eslint/
│       ├── typescript/
│       └── jest/
├── infrastructure/             # Terraform definitions
│   ├── main.tf                 # Main infrastructure
│   ├── variables.tf            # Terraform variables
│   ├── outputs.tf              # Infrastructure outputs
│   └── environments/           # Environment-specific configs
│       ├── dev/
│       ├── staging/
│       └── prod/
├── scripts/                    # Build/deploy scripts
│   ├── build.sh               # Build all services
│   ├── deploy.sh              # Deploy to environment
│   └── test.sh                # Run all tests
├── docs/                       # Documentation
│   ├── brief.md               # Project Brief
│   ├── prd.md                 # Product Requirements
│   ├── architecture.md        # Architecture Document
│   └── api/                   # API documentation
├── .env.example                # Environment template
├── package.json                # Root package.json with workspaces
├── pnpm-workspace.yaml         # PNPM workspace configuration
└── README.md
```

## Development Workflow

### Local Development Setup

#### Prerequisites
```bash
# Required tools
node --version  # >= 18.0.0
python --version  # >= 3.11
pnpm --version  # >= 8.0.0
docker --version  # >= 20.0.0
gcloud --version  # Google Cloud SDK
```

#### Initial Setup
```bash
# Clone repository
git clone https://github.com/your-org/foodlens.git
cd foodlens

# Install dependencies
pnpm install

# Setup environment files
cp .env.example .env
# Edit .env with your local values

# Start databases (using Docker Compose)
docker-compose up -d postgres redis

# Run database migrations
pnpm run db:migrate

# Seed initial food data
pnpm run db:seed
```

#### Development Commands
```bash
# Start all services
pnpm run dev

# Start frontend only
pnpm run dev:web

# Start backend only
pnpm run dev:api

# Start ML service only
pnpm run dev:ml

# Run tests
pnpm run test

# Run tests for specific package
pnpm run test:web
pnpm run test:api
pnpm run test:ml

# Run E2E tests
pnpm run test:e2e
```

### Environment Configuration

#### Required Environment Variables
```bash
# Frontend (.env.local)
VITE_SUPABASE_URL=your_supabase_url
VITE_SUPABASE_ANON_KEY=your_supabase_anon_key
VITE_API_URL=http://localhost:8000
VITE_ENABLE_MOCK_API=false

# Backend (.env)
DATABASE_URL=postgresql://user:pass@localhost:5432/foodlens
SUPABASE_URL=your_supabase_url
SUPABASE_SERVICE_KEY=your_supabase_service_key
CLOUDFLARE_R2_ACCESS_KEY=your_r2_access_key
CLOUDFLARE_R2_SECRET_KEY=your_r2_secret_key
CLOUDFLARE_R2_BUCKET=foodlens-images
FDC_API_KEY=your_fdc_api_key
ML_SERVICE_URL=http://localhost:8001

# ML Service (.env)
MODEL_PATH=models/yolov8n.pt
INFERENCE_TIMEOUT=30
MAX_IMAGE_SIZE=1024

# Shared
NODE_ENV=development
LOG_LEVEL=debug
```

## Deployment Architecture

### Deployment Strategy

**Frontend Deployment:**
- **Platform:** Vercel (Primary) / Netlify (Secondary)
- **Build Command:** `pnpm run build:web`
- **Output Directory:** `apps/web/dist`
- **CDN/Edge:** Built-in Vercel Edge Network with automatic optimization

**Backend Deployment:**
- **Platform:** Google Cloud Run
- **Build Command:** `docker build -t foodlens-api .`
- **Deployment Method:** `gcloud run deploy foodlens-api --image gcr.io/foodlens/foodlens-api`

**ML Service Deployment:**
- **Platform:** Google Cloud Run (separate service)
- **Build Command:** `docker build -t foodlens-ml -f apps/ml/Dockerfile .`
- **Deployment Method:** `gcloud run deploy foodlens-ml --image gcr.io/foodlens/foodlens-ml`

### CI/CD Pipeline
```yaml
# .github/workflows/ci.yaml
name: CI/CD Pipeline

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'pnpm'

      - name: Install dependencies
        run: pnpm install --frozen-lockfile

      - name: Run tests
        run: pnpm run test

      - name: Run E2E tests
        run: pnpm run test:e2e

  deploy-frontend:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - name: Deploy to Vercel
        uses: amondnet/vercel-action@v25
        with:
          vercel-token: ${{ secrets.VERCEL_TOKEN }}
          vercel-org-id: ${{ secrets.ORG_ID }}
          vercel-project-id: ${{ secrets.PROJECT_ID }}
          working-directory: ./apps/web

  deploy-backend:
    needs: test
    runs-on: ubuntu-latest
    if: github.ref == 'refs/heads/main'
    steps:
      - uses: actions/checkout@v4
      - name: Deploy to Cloud Run
        run: |
          gcloud auth configure-docker
          docker build -t gcr.io/foodlens/foodlens-api:${{ github.sha }} .
          docker push gcr.io/foodlens/foodlens-api:${{ github.sha }}
          gcloud run deploy foodlens-api --image gcr.io/foodlens/foodlens-api:${{ github.sha }}
```

### Environments
| Environment | Frontend URL | Backend URL | Purpose |
|-------------|--------------|-------------|---------|
| Development | http://localhost:3000 | http://localhost:8000 | Local development |
| Staging | https://staging.foodlens.app | https://api-staging.foodlens.app | Pre-production testing |
| Production | https://foodlens.app | https://api.foodlens.app | Live environment |

## Security and Performance

### Security Requirements

**Frontend Security:**
- CSP Headers: Default-src 'self'; img-src 'self' data: blob:; connect-src 'self' https://api.foodlens.app
- XSS Prevention: React's built-in XSS protection + Content Security Policy
- Secure Storage: httpOnly cookies for auth tokens, localStorage for non-sensitive data

**Backend Security:**
- Input Validation: Pydantic schemas for all API inputs
- Rate Limiting: 100 requests/minute per user, 1000 requests/minute globally
- CORS Policy: Restrict to known origins during development, specific domains in production

**Authentication Security:**
- Token Storage: httpOnly cookies with Secure flag
- Session Management: JWT tokens with 15-minute expiration + refresh tokens
- Password Policy: Minimum 8 characters, at least one number and one letter

### Performance Optimization

**Frontend Performance:**
- Bundle Size Target: < 500KB (gzipped) initial load
- Loading Strategy: Code splitting by route, lazy load components
- Caching Strategy: Service Worker for API responses, browser cache for assets

**Backend Performance:**
- Response Time Target: P95 < 3 seconds for API calls
- Database Optimization: Connection pooling, proper indexing, query optimization
- Caching Strategy: Redis for FDC API responses, application-level caching for frequent queries

## Testing Strategy

### Testing Pyramid
```
    E2E Tests
    /        \
  Integration Tests
  /            \
Frontend Unit  Backend Unit
```

### Test Organization

#### Frontend Tests
```
apps/web/src/
├── __tests__/
│   ├── components/          # Component unit tests
│   ├── hooks/              # Hook tests
│   ├── services/           # Service tests
│   └── utils/              # Utility tests
├── __e2e__/                # E2E test specs
│   ├── auth.spec.ts
│   ├── analysis.spec.ts
│   └── history.spec.ts
└── __integration__/        # Integration tests
    └── api.spec.ts
```

#### Backend Tests
```
apps/api/src/
├── __tests__/
│   ├── unit/
│   │   ├── services/       # Service unit tests
│   │   ├── models/         # Model tests
│   │   └── utils/          # Utility tests
│   ├── integration/
│   │   ├── api/            # API endpoint tests
│   │   └── database/       # Database integration tests
│   └── conftest.py         # Test configuration
```

#### E2E Tests
```
apps/web/__e2e__/
├── fixtures/               # Test data
├── support/                # Test utilities
├── auth.spec.ts           # Authentication flows
├── analysis.spec.ts       # Full analysis workflow
└── history.spec.ts        # History management
```

### Test Examples

#### Frontend Component Test
```typescript
// apps/web/src/components/__tests__/CameraButton.test.tsx
import { render, screen, fireEvent } from '@testing-library/react';
import { CameraButton } from '../camera/CameraButton';

describe('CameraButton', () => {
  it('should render camera button', () => {
    render(<CameraButton onCapture={jest.fn()} />);
    expect(screen.getByRole('button', { name: /take photo/i })).toBeInTheDocument();
  });

  it('should call onCapture when clicked', () => {
    const mockOnCapture = jest.fn();
    render(<CameraButton onCapture={mockOnCapture} />);

    fireEvent.click(screen.getByRole('button'));
    expect(mockOnCapture).toHaveBeenCalledTimes(1);
  });
});
```

#### Backend API Test
```python
# apps/api/src/__tests__/integration/test_analyses.py
import pytest
from fastapi.testclient import TestClient
from sqlalchemy.orm import Session

from main import app
from models.database import get_db, User

client = TestClient(app)

@pytest.fixture
def test_user(db: Session):
    """Create test user for authentication"""
    user = User(email="test@example.com")
    db.add(user)
    db.commit()
    db.refresh(user)
    return user

@pytest.fixture
def auth_headers(test_user: User):
    """Create authenticated headers"""
    # Create valid JWT token for test user
    token = create_test_token(test_user.id)
    return {"Authorization": f"Bearer {token}"}

def test_create_analysis(auth_headers, test_image_file):
    """Test creating a new analysis"""
    response = client.post(
        "/api/v1/analyze",
        json={"imageKey": "test-image.jpg"},
        headers=auth_headers
    )

    assert response.status_code == 202
    data = response.json()
    assert "analysisId" in data
    assert data["status"] == "pending"

def test_get_analysis(auth_headers, existing_analysis):
    """Test retrieving analysis details"""
    response = client.get(
        f"/api/v1/analyses/{existing_analysis.id}",
        headers=auth_headers
    )

    assert response.status_code == 200
    data = response.json()
    assert data["id"] == existing_analysis.id
    assert "detections" in data
```

#### E2E Test
```typescript
// apps/web/__e2e__/analysis.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Nutritional Analysis', () => {
  test('should complete full analysis workflow', async ({ page }) => {
    // Login
    await page.goto('/auth/login');
    await page.fill('[data-testid="email"]', 'test@example.com');
    await page.fill('[data-testid="password"]', 'password123');
    await page.click('[data-testid="login-button"]');

    // Take photo
    await page.click('[data-testid="camera-button"]');
    await page.setInputFiles('[data-testid="file-input"]', 'test-images/salad.jpg');

    // Wait for analysis
    await expect(page.locator('[data-testid="analysis-status"]')).toHaveText('Analyzing...');
    await expect(page.locator('[data-testid="confirmation-screen"]')).toBeVisible({ timeout: 10000 });

    // Confirm detections
    await page.click('[data-testid="confirm-button"]');

    // View results
    await expect(page.locator('[data-testid="results-screen"]')).toBeVisible();
    await expect(page.locator('[data-testid="total-calories"]')).toContainText('calories');
  });
});
```

## Coding Standards

### Critical Fullstack Rules

- **Type Sharing:** Always define types in packages/shared and import from there
- **API Calls:** Never make direct HTTP calls - use the service layer
- **Environment Variables:** Access only through config objects, never process.env directly
- **Error Handling:** All API routes must use the standard error handler
- **State Updates:** Never mutate state directly - use proper state management patterns
- **Database Transactions:** Always use database transactions for multi-table operations
- **Authentication:** All protected routes must use the get_current_user dependency
- **Validation:** All API inputs must be validated using Pydantic schemas
- **Image Processing:** Never store original images permanently - implement 48-hour expiration
- **ML Confidence:** Set minimum confidence threshold of 0.6 for food detections

### Naming Conventions

| Element | Frontend | Backend | Example |
|---------|----------|---------|---------|
| Components | PascalCase | - | `UserProfile.tsx` |
| Hooks | camelCase with 'use' | - | `useAuth.ts` |
| API Routes | - | kebab-case | `/api/user-profile` |
| Database Tables | - | snake_case | `user_profiles` |
| Files | kebab-case | snake_case | `camera-button.tsx` |
| Constants | UPPER_SNAKE | UPPER_SNAKE | `API_BASE_URL` |
| Functions | camelCase | snake_case | `getUserData()` |

## Error Handling Strategy

### Error Flow
```mermaid
sequenceDiagram
    participant Client
    participant Frontend
    participant API
    participant Database

    Client->>Frontend: User action
    Frontend->>API: API request
    API->>Database: Query/Operation
    Database-->>API: Error

    API->>API: Log error
    API->>API: Format error response
    API-->>Frontend: Error response with details

    Frontend->>Frontend: Display user-friendly error
    Frontend->>Client: Error notification
```

### Error Response Format
```typescript
interface ApiError {
  error: {
    code: string;
    message: string;
    details?: Record<string, any>;
    timestamp: string;
    requestId: string;
  };
}
```

### Frontend Error Handling
```typescript
// utils/errorHandler.ts
import { toast } from 'react-hot-toast';

export const handleApiError = (error: any) => {
  if (error.response?.data?.error) {
    const { code, message } = error.response.data.error;

    switch (code) {
      case 'VALIDATION_ERROR':
        toast.error('Please check your input and try again');
        break;
      case 'AUTHENTICATION_ERROR':
        toast.error('Please log in to continue');
        break;
      case 'RATE_LIMIT_ERROR':
        toast.error('Too many requests. Please try again later');
        break;
      default:
        toast.error(message || 'Something went wrong');
    }
  } else {
    toast.error('Network error. Please check your connection');
  }
};
```

### Backend Error Handling
```python
# utils/exceptions.py
from fastapi import HTTPException, status

class FoodLensException(Exception):
    """Base exception for FoodLens application"""
    def __init__(self, message: str, code: str = "INTERNAL_ERROR"):
        self.message = message
        self.code = code
        super().__init__(self.message)

class ValidationException(FoodLensException):
    def __init__(self, message: str):
        super().__init__(message, "VALIDATION_ERROR")

class AuthenticationException(FoodLensException):
    def __init__(self, message: str = "Authentication required"):
        super().__init__(message, "AUTHENTICATION_ERROR")

# utils/error_handler.py
from fastapi import Request, HTTPException
from fastapi.responses import JSONResponse
import uuid
import time

async def global_exception_handler(request: Request, exc: Exception):
    """Global exception handler for FoodLens API"""

    request_id = str(uuid.uuid4())
    timestamp = time.time()

    # Log the error
    logger.error(f"Request {request_id} failed: {str(exc)}", exc_info=True)

    # Format error response
    if isinstance(exc, FoodLensException):
        status_code = 400
        error_response = {
            "error": {
                "code": exc.code,
                "message": exc.message,
                "timestamp": timestamp,
                "requestId": request_id
            }
        }
    else:
        status_code = 500
        error_response = {
            "error": {
                "code": "INTERNAL_ERROR",
                "message": "An unexpected error occurred",
                "timestamp": timestamp,
                "requestId": request_id
            }
        }

    return JSONResponse(
        status_code=status_code,
        content=error_response
    )
```

## Monitoring and Observability

### Monitoring Stack
- **Frontend Monitoring:** Google Analytics for user behavior, Vercel Analytics for performance
- **Backend Monitoring:** Google Cloud Logging for application logs, Cloud Monitoring for metrics
- **Error Tracking:** Sentry integration for both frontend and backend errors
- **Performance Monitoring:** Core Web Vitals tracking, API response time monitoring

### Key Metrics

**Frontend Metrics:**
- Core Web Vitals (LCP, FID, CLS)
- JavaScript errors (tracked by Sentry)
- API response times (tracked by React Query)
- User interactions (camera clicks, analysis completion)

**Backend Metrics:**
- Request rate (requests per minute)
- Error rate (percentage of failed requests)
- Response time (P50, P95, P99 latencies)
- Database query performance (slow query identification)
- ML inference time and accuracy metrics

## Checklist Results Report

**Architecture Checklist Results:**
- ✅ Technical stack selected and justified
- ✅ Repository structure defined with monorepo approach
- ✅ API specification completed with OpenAPI 3.0
- ✅ Database schema designed with proper relationships
- ✅ Security requirements addressed (auth, validation, CORS)
- ✅ Performance optimization strategies defined
- ✅ Testing strategy comprehensive (unit, integration, E2E)
- ✅ Deployment architecture documented with CI/CD
- ✅ Error handling strategy implemented
- ✅ Monitoring and observability planned
- ✅ Cost optimization aligned with MVP constraints
- ✅ ML integration architecture designed
- ✅ Scalability considerations addressed

**Next Steps:**
1. Set up development environment and repositories
2. Implement authentication flow
3. Build image upload and storage pipeline
4. Integrate ML inference service
5. Develop frontend analysis workflow
6. Implement testing strategy
7. Deploy to staging environment
8. Conduct end-to-end testing
9. Deploy to production