# STANDARDS-NODE.md

## Core Philosophy
**Reliability First**: Social media monitoring requires consistent data collection and processing. The system fails fast on critical operations while implementing graceful degradation for non-essential features, with environment-aware behavior.

## Error Handling Standards

### Error Handling Strategy Matrix

| Category | Production | Development | Testing |
|----------|------------|-------------|---------|
| **Data Ingestion** | Fail Fast + Alert | Fail Fast + Log | Fail Fast + Log |
| **Data Processing** | Retry with Backoff | Fail Fast | Fail Fast |
| **API Operations** | Circuit Breaker | Fail Fast | Mock Response |
| **User Authentication** | Fail Fast | Fail Fast | Fail Fast |
| **Analytics/Metrics** | Degrade + Log | Degrade + Log | Degrade + Log |

### Node.js Error Implementation Pattern

```javascript
// Centralized error handling with custom error classes
class TrendScoutError extends Error {
    constructor(name, httpCode, description, isOperational) {
        super(description);
        
        Object.setPrototypeOf(this, new.target.prototype);
        
        this.name = name;
        this.httpCode = httpCode;
        this.isOperational = isOperational;
        
        Error.captureStackTrace(this);
    }
}

class AppError extends TrendScoutError {
    constructor(name, httpCode, description, isOperational = true) {
        super(name, httpCode, description, isOperational);
    }
}

// Error severity levels
const ErrorSeverity = {
    CRITICAL: 'critical',  // Data integrity, authentication
    HIGH: 'high',         // API failures, processing errors
    MEDIUM: 'medium',     // Analytics, reporting
    LOW: 'low'           // UI updates, logging
};

// Error constructors
function createCriticalError(code, message, originalError) {
    const error = new AppError(code, 500, message, true);
    error.severity = ErrorSeverity.CRITICAL;
    error.originalError = originalError;
    return error;
}

function createDegradableError(code, message, context) {
    const error = new AppError(code, 500, message, true);
    error.severity = ErrorSeverity.MEDIUM;
    error.context = context;
    return error;
}

module.exports = {
    TrendScoutError,
    AppError,
    ErrorSeverity,
    createCriticalError,
    createDegradableError
};
```

### Centralized Error Handling Flow

```javascript
// DAL layer - don't handle errors here, just throw
const addDocument = async (newCustomer) => {
    try {
        const result = await db.collection('customers').insertOne(newCustomer);
        return result;
    } catch (error) {
        throw new AppError('DB_INSERT_FAILED', 500, 'Failed to insert customer', true);
    }
};

// API route code - catch and forward to middleware
app.post('/api/customers', async (req, res, next) => {
    try {
        const result = await customerService.addNew(req.body);
        res.status(201).json(result);
    } catch (error) {
        next(error);
    }
});

// Error handling middleware - delegate to centralized handler
app.use(async (err, req, res, next) => {
    await errorHandler.handleError(err, res);
});

// Handle uncaught exceptions and unhandled rejections
process.on('uncaughtException', (error) => {
    errorHandler.handleError(error);
    if (!errorHandler.isTrustedError(error)) {
        process.exit(1);
    }
});

process.on('unhandledRejection', (reason) => {
    throw new Error(reason);
});
```

### Async/Await Error Handling

```javascript
// Good: Use async/await with try/catch
async function executeAsyncTask() {
    try {
        const valueA = await functionA();
        const valueB = await functionB(valueA);
        const valueC = await functionC(valueB);
        return await functionD(valueC);
    } catch (err) {
        logger.error('Async task failed', { error: err.message, stack: err.stack });
        throw err;
    } finally {
        await alwaysExecuteThisFunction();
    }
}

// Avoid: Nested callback hell
// getData(someParameter, function(err, result) {
//     if(err !== null) {
//         getMoreData(a, function(err, result) {
//             if(err !== null) {
//                 // callback hell continues...
//             }
//         });
//     }
// });
```

### Production Error Handling

```javascript
// Production error handler - don't leak sensitive information
app.use((err, req, res, next) => {
    // Log the full error internally
    logger.error('Request error', {
        error: err.message,
        stack: err.stack,
        requestId: req.id,
        userId: req.user?.id,
        url: req.originalUrl,
        method: req.method
    });
    
    // Send sanitized response to client
    res.status(err.httpCode || 500);
    
    if (process.env.NODE_ENV === 'production') {
        res.json({
            error: {
                message: err.isOperational ? err.message : 'Internal server error',
                code: err.name || 'INTERNAL_ERROR'
            }
        });
    } else {
        // Development: include stack trace
        res.json({
            error: {
                message: err.message,
                code: err.name,
                stack: err.stack
            }
        });
    }
});
```

## Project Structure Standards

### Domain-Driven Structure

```
frontend/
├── src/
│   ├── components/         # Reusable UI components
│   │   ├── common/        # Generic components
│   │   │   ├── Button/
│   │   │   ├── Modal/
│   │   │   └── LoadingSpinner/
│   │   ├── dashboard/     # Dashboard-specific components
│   │   │   ├── MetricsCard/
│   │   │   ├── TrendChart/
│   │   │   └── AlertsList/
│   │   └── auth/          # Authentication components
│   │       ├── LoginForm/
│   │       └── SignupForm/
│   │
│   ├── pages/             # Route components
│   │   ├── Dashboard/
│   │   ├── Projects/
│   │   ├── Settings/
│   │   └── Auth/
│   │
│   ├── hooks/             # Custom React hooks
│   │   ├── useAuth.ts
│   │   ├── useProjects.ts
│   │   └── useInsights.ts
│   │
│   ├── services/          # API client services
│   │   ├── api.ts         # Base API client
│   │   ├── auth.ts        # Authentication API
│   │   ├── projects.ts    # Projects API
│   │   └── insights.ts    # Insights API
│   │
│   ├── store/             # State management
│   │   ├── authStore.ts   # Authentication state
│   │   ├── projectStore.ts # Projects state
│   │   └── insightStore.ts # Insights state
│   │
│   ├── types/             # TypeScript type definitions
│   │   ├── api.ts
│   │   ├── auth.ts
│   │   └── project.ts
│   │
│   └── utils/             # Utility functions
│       ├── formatters.ts
│       ├── validators.ts
│       └── constants.ts
│
├── public/                # Static assets
└── package.json
```

### Business Component Layering

```
my-system/
├── apps/ (components)
│   ├── orders/
│   │   ├── entry-points/
│   │   │   ├── api/        # Controllers
│   │   │   └── message-queue/ # Message consumers
│   │   ├── domain/        # Business logic, DTOs, services
│   │   └── data-access/   # Database calls without ORM
│   ├── users/
│   └── payments/
├── libraries/ (generic cross-component functionality)
│   ├── logger/
│   │   ├── package.json
│   │   └── src/
│   │       └── index.js
│   ├── authenticator/
│   └── validator/
```

### File Size and Separation Rules

- **Max file size**: 200 lines for React components, 300 lines for Node.js modules
- **Single Responsibility**: Each file has ONE primary purpose
- **Explicit Entry Points**: Use index.js to export public functionality

```javascript
// Good: Explicit module entry points
// index.js
module.exports.SMSWithMedia = require('./providers/media/media-provider.js');
module.exports.SMSBasic = require('./providers/basic/basic-provider.js');

// Client code
const { SMSWithMedia } = require('./SMSProvider');

// Avoid: Direct internal file access
// const SMSWithMedia = require('./SMSProvider/providers/media/media-provider.js');
```

## TypeScript Configuration Standards

### Type Definitions

```typescript
// src/types/config.ts
export interface AppConfig {
    apiBaseUrl: string;
    environment: 'development' | 'production' | 'testing';
    firebase: FirebaseConfig;
    features: FeatureFlags;
}

export interface FirebaseConfig {
    apiKey: string;
    authDomain: string;
    projectId: string;
}

export interface FeatureFlags {
    realTimeUpdates: boolean;
    advancedAnalytics: boolean;
    exportFeature: boolean;
}

// src/types/api.ts
export interface ApiResponse<T> {
    success: boolean;
    data?: T;
    error?: {
        message: string;
        code: string;
    };
}

export interface PaginatedResponse<T> extends ApiResponse<T[]> {
    pagination: {
        page: number;
        limit: number;
        total: number;
        hasNext: boolean;
    };
}
```

### Configuration Service

```typescript
// src/services/config.ts
class ConfigService {
    private config: AppConfig;

    constructor() {
        this.config = {
            apiBaseUrl: import.meta.env.VITE_API_BASE_URL || 'http://localhost:8080',
            environment: (import.meta.env.VITE_ENVIRONMENT as AppConfig['environment']) || 'development',
            firebase: {
                apiKey: import.meta.env.VITE_FIREBASE_API_KEY!,
                authDomain: import.meta.env.VITE_FIREBASE_AUTH_DOMAIN!,
                projectId: import.meta.env.VITE_FIREBASE_PROJECT_ID!,
            },
            features: {
                realTimeUpdates: import.meta.env.VITE_REAL_TIME_UPDATES === 'true',
                advancedAnalytics: import.meta.env.VITE_ADVANCED_ANALYTICS === 'true',
                exportFeature: import.meta.env.VITE_EXPORT_FEATURE === 'true',
            },
        };

        this.validateConfig();
    }

    private validateConfig(): void {
        if (!this.config.firebase.apiKey) {
            throw new Error('Firebase API key is required');
        }
        // Additional validation...
    }

    public get(): AppConfig {
        return this.config;
    }
}

export const configService = new ConfigService();
```

## Naming Conventions

### JavaScript/TypeScript Naming Standards

```javascript
// UPPER_SNAKE_CASE for global/static constants
let MUTABLE_GLOBAL = "mutable value";
const GLOBAL_CONSTANT = "immutable value";
const CONFIG = {
    key: "value",
};

// Examples from Node.js ecosystem
const PI = 3.141592653589793;
const HTTP_STATUS_OK = 200;
const HTTP_STATUS_CREATED = 201;

// UpperCamelCase for classes
class SomeClassExample {
    // UPPER_SNAKE_CASE for static class properties
    static STATIC_PROPERTY = "value";
}

// lowerCamelCase for functions and variables
function doSomething() {
    const someConstExample = "immutable value";
    let someMutableExample = "mutable value";
}

// Use descriptive names for functions
// Good:
function calculateEngagementScore(likes, shares, comments, reach) {
    if (reach === 0) return 0;
    return ((likes + shares + comments * 2) * 1000) / reach;
}

// Avoid generic names
// Bad:
function helper() { }
function util() { }
```

### React Component Naming

```typescript
// UpperCamelCase for components
export const MetricsCard: React.FC<MetricsCardProps> = ({ metrics }) => {
    return (
        <div className="metrics-card">
            {/* Component content */}
        </div>
    );
};

// Props interface naming
interface MetricsCardProps {
    metrics: ProjectMetrics;
    onRefresh?: () => void;
    isLoading?: boolean;
}

// Custom hooks: use prefix
export const useAuth = () => {
    const [user, setUser] = useState<User | null>(null);
    // Hook logic
    return { user, login, logout };
};
```

## Return Type Standards

### TypeScript Return Patterns

```typescript
// Preferred: Typed interfaces for complex returns
interface ProjectAnalytics {
    totalMentions: number;
    sentimentDistribution: SentimentDistribution;
    topKeywords: KeywordMetric[];
    competitorComparison: CompetitorMetric[];
    trendData: TrendPoint[];
}

interface SentimentDistribution {
    positive: number;
    negative: number;
    neutral: number;
}

async function getProjectAnalytics(projectId: string): Promise<ProjectAnalytics> {
    const response = await apiClient.get(`/projects/${projectId}/analytics`);
    return response.data;
}

// For simple operations: Use Result pattern for error handling
type Result<T, E = Error> = 
    | { success: true; data: T }
    | { success: false; error: E };

async function createProject(projectData: CreateProjectRequest): Promise<Result<Project>> {
    try {
        const response = await apiClient.post('/projects', projectData);
        return { success: true, data: response.data };
    } catch (error) {
        return { success: false, error: error as Error };
    }
}
```

## Testing Standards

### Testing Philosophy

**Component-Focused + User Workflows:**
- Test user interactions and component behavior
- Focus on integration testing over isolated unit tests
- Mock external APIs and services
- Test error states and edge cases

### React Testing Structure

```
frontend/
├── src/
│   ├── __tests__/              # Component and integration tests
│   │   ├── components/
│   │   │   ├── Dashboard.test.tsx
│   │   │   └── ProjectSetup.test.tsx
│   │   ├── hooks/
│   │   │   └── useAuth.test.ts
│   │   └── services/
│   │       └── api.test.ts
│   │
│   ├── __mocks__/              # Service mocks
│   │   ├── firebase.ts
│   │   └── apiClient.ts
│   │
│   └── test-utils/             # Testing utilities
│       ├── render.tsx          # Custom render with providers
│       ├── mockData.ts         # Mock data generators
│       └── testServer.ts       # MSW mock server
```

### Test Naming Conventions

```javascript
// Good: Descriptive test names with 3 parts
describe('Products Service', () => {
    describe('Add new product', () => {
        it('When no price is specified, then the product status is pending approval', () => {
            const newProduct = new ProductService().add(/* ... */);
            expect(newProduct.status).to.equal('pendingApproval');
        });
    });
});

// Avoid: Ambiguous test names
describe('Products Service', () => {
    describe('Add new product', () => {
        it('Should return the right status', () => {
            // What is this test checking? What scenario and expectation?
            const newProduct = new ProductService().add(/* ... */);
            expect(newProduct.status).to.equal('pendingApproval');
        });
    });
});
```

### AAA Test Structure

```javascript
describe('Customer classifier', () => {
    test('When customer spent more than 500$, should be classified as premium', () => {
        // Arrange
        const customerToClassify = { spent: 505, joined: new Date(), id: 1 };
        const DBStub = sinon.stub(dataAccess, 'getCustomer')
            .returns({ id: 1, classification: 'regular' });

        // Act
        const receivedClassification = customerClassifier.classifyCustomer(customerToClassify);

        // Assert
        expect(receivedClassification).toMatch('premium');
    });
});
```

### API Testing with Supertest

```javascript
const request = require('supertest');
const app = require('../app');

describe('API Endpoints', () => {
    describe('GET /api/projects', () => {
        it('Should return user projects with valid authentication', async () => {
            const response = await request(app)
                .get('/api/projects')
                .set('Authorization', `Bearer ${validToken}`)
                .expect('Content-Type', /json/)
                .expect(200);
            
            expect(response.body.success).toBe(true);
            expect(Array.isArray(response.body.data)).toBe(true);
        });
        
        it('Should return 401 when no authentication provided', async () => {
            await request(app)
                .get('/api/projects')
                .expect(401);
        });
    });
});
```

### Error Flow Testing

```javascript
test("When exception is thrown during request, Then logger reports the mandatory fields", async () => {
    // Arrange
    const orderToAdd = {
        userId: 1,
        productId: 2,
    };

    sinon
        .stub(OrderRepository.prototype, "addOrder")
        .rejects(new AppError("saving-failed", "Order could not be saved", 500));
    const loggerDouble = sinon.stub(logger, "error");

    // Act
    const receivedResponse = await axiosAPIClient.post("/order", orderToAdd);

    // Assert
    expect(receivedResponse.status).toBe(500);
    expect(loggerDouble.lastCall.firstArg).toMatchObject({
        name: "saving-failed",
        status: 500,
        stack: expect.any(String),
        message: expect.any(String),
    });
});
```

## Logging Standards

### Frontend Logging

```typescript
export enum LogLevel {
    DEBUG = 'debug',
    INFO = 'info',
    WARN = 'warn',
    ERROR = 'error',
}

export enum LogContext {
    USER_INTERACTION = 'user_interaction',
    API_REQUEST = 'api_request',
    STATE_CHANGE = 'state_change',
    ERROR_BOUNDARY = 'error_boundary',
    PERFORMANCE = 'performance',
}

interface LogEntry {
    timestamp: string;
    level: LogLevel;
    event: string;
    context: LogContext;
    userId?: string;
    sessionId: string;
    metadata?: Record<string, any>;
}

class Logger {
    private sessionId: string;
    private userId?: string;

    constructor() {
        this.sessionId = crypto.randomUUID();
    }

    setUserId(userId: string): void {
        this.userId = userId;
    }

    log(level: LogLevel, event: string, context: LogContext, metadata?: Record<string, any>): void {
        const entry: LogEntry = {
            timestamp: new Date().toISOString(),
            level,
            event,
            context,
            sessionId: this.sessionId,
            userId: this.userId,
            metadata,
        };

        // Development: log to console
        if (import.meta.env.DEV) {
            console.log(JSON.stringify(entry, null, 2));
        }

        // Production: send to logging service
        if (import.meta.env.PROD) {
            this.sendToLoggingService(entry);
        }
    }

    private async sendToLoggingService(entry: LogEntry): Promise<void> {
        try {
            await fetch('/api/logs', {
                method: 'POST',
                headers: { 'Content-Type': 'application/json' },
                body: JSON.stringify(entry),
            });
        } catch (error) {
            console.error('Failed to send log entry:', error);
        }
    }
}

export const logger = new Logger();

// Usage example
export function useProjectAnalytics(projectId: string) {
    const [analytics, setAnalytics] = useState<ProjectAnalytics | null>(null);

    useEffect(() => {
        logger.log(
            LogLevel.INFO,
            'analytics_requested',
            LogContext.USER_INTERACTION,
            { projectId }
        );
        
        // Fetch analytics...
    }, [projectId]);

    return analytics;
}
```

## Import Standards

### Node.js Import Organization

```javascript
// Node.js built-in modules (use 'node:' prefix)
import { createServer } from 'node:http';
import { readFile } from 'node:fs/promises';
import { join } from 'node:path';

// Third-party packages
import express from 'express';
import helmet from 'helmet';
import cors from 'cors';

// Local modules
import { authMiddleware } from './middleware/auth.js';
import { errorHandler } from './middleware/errorHandler.js';
import { projectRoutes } from './routes/projects.js';
```

### React Import Organization

```typescript
// React and core libraries
import React, { useState, useEffect, useCallback } from 'react';
import { useNavigate, useParams } from 'react-router-dom';

// Third-party UI libraries
import { Card, CardContent, CardHeader } from '@/components/ui/card';
import { Button } from '@/components/ui/button';
import { toast } from 'sonner';

// Internal services and utilities
import { apiClient } from '@/services/api';
import { useAuth } from '@/hooks/useAuth';
import { formatNumber, formatDate } from '@/utils/formatters';

// Internal components
import { MetricsCard } from '@/components/dashboard/MetricsCard';
import { TrendChart } from '@/components/dashboard/TrendChart';
import { LoadingSpinner } from '@/components/common/LoadingSpinner';

// Types
import type { Project, ProjectAnalytics } from '@/types/project';
```

## Security Standards

### Input Validation and Sanitization

```javascript
import validator from 'validator';
import xss from 'xss';

// Validate and sanitize all inputs
function validateProjectInput(input) {
    const errors = [];
    
    // Validate required fields
    if (!input.name || typeof input.name !== 'string') {
        errors.push('Project name is required');
    } else if (input.name.length < 1 || input.name.length > 100) {
        errors.push('Project name must be between 1 and 100 characters');
    }
    
    // Validate email if provided
    if (input.email && !validator.isEmail(input.email)) {
        errors.push('Invalid email format');
    }
    
    // Validate keywords array
    if (!Array.isArray(input.keywords) || input.keywords.length === 0) {
        errors.push('At least one keyword is required');
    } else if (input.keywords.length > 10) {
        errors.push('Maximum 10 keywords allowed');
    }
    
    return errors;
}

function sanitizeInput(input) {
    return {
        ...input,
        name: xss(validator.escape(input.name?.trim() || '')),
        description: xss(input.description?.trim() || ''),
        keywords: input.keywords?.map(keyword => 
            xss(validator.escape(keyword.trim()))
        ).filter(Boolean) || []
    };
}

// API endpoint with validation
app.post('/api/projects', async (req, res, next) => {
    try {
        // Validate input
        const validationErrors = validateProjectInput(req.body);
        if (validationErrors.length > 0) {
            return res.status(400).json({
                success: false,
                error: {
                    message: 'Validation failed',
                    details: validationErrors
                }
            });
        }
        
        // Sanitize input
        const sanitizedInput = sanitizeInput(req.body);
        
        // Process request...
        const project = await projectService.create(sanitizedInput);
        res.status(201).json({ success: true, data: project });
    } catch (error) {
        next(error);
    }
});
```

### Safe HTML Output

```typescript
// Avoid dangerous HTML injection points
const SafeHTML: React.FC<{ content: string }> = ({ content }) => {
    // Use DOMPurify for sanitizing HTML content
    const sanitizedContent = DOMPurify.sanitize(content);
    
    return (
        <div 
            dangerouslySetInnerHTML={{ __html: sanitizedContent }}
        />
    );
};

// Better: Use text content when possible
const SafeText: React.FC<{ content: string }> = ({ content }) => {
    return <div>{content}</div>; // Automatically escapes content
};

// Never put untrusted data directly in:
// <script>...NEVER PUT UNTRUSTED DATA HERE...</script>
// <!--...NEVER PUT UNTRUSTED DATA HERE...-->
// <div ...NEVER PUT UNTRUSTED DATA HERE...=test />
// <NEVER PUT UNTRUSTED DATA HERE... href="/test" />
// <style>...NEVER PUT UNTRUSTED DATA HERE...</style>
```

## Performance Standards

### Async/Await Best Practices

```javascript
// Good: Parallel execution when possible
async function fetchProjectData(projectId) {
    try {
        // Execute independent operations in parallel
        const [project, analytics, alerts] = await Promise.all([
            projectService.getById(projectId),
            analyticsService.getAnalytics(projectId),
            alertService.getAlerts(projectId)
        ]);
        
        return { project, analytics, alerts };
    } catch (error) {
        logger.error('Failed to fetch project data', { projectId, error: error.message });
        throw error;
    }
}

// Good: Sequential when operations depend on each other
async function processProjectWorkflow(projectId) {
    try {
        const project = await projectService.getById(projectId);
        const rawData = await dataService.fetchRawData(project.keywords);
        const processedData = await processingService.analyze(rawData);
        const insights = await insightService.generateInsights(processedData);
        
        return insights;
    } catch (error) {
        logger.error('Project workflow failed', { projectId, error: error.message });
        throw error;
    }
}
```

### React Performance Patterns

```typescript
// Use React.memo for expensive components
const ExpensiveComponent = React.memo<ExpensiveComponentProps>(({ data, onUpdate }) => {
    // Component implementation
}, (prevProps, nextProps) => {
    // Custom comparison function
    return prevProps.data.id === nextProps.data.id &&
           prevProps.data.lastModified === nextProps.data.lastModified;
});

// Use useMemo for expensive calculations
const Dashboard: React.FC<DashboardProps> = ({ projectData }) => {
    const expensiveMetrics = useMemo(() => {
        return calculateComplexMetrics(projectData);
    }, [projectData.id, projectData.lastModified]);
    
    const handleRefresh = useCallback(async () => {
        await refreshProjectData(projectData.id);
    }, [projectData.id]);
    
    return (
        <div>
            <MetricsCard metrics={expensiveMetrics} />
            <Button onClick={handleRefresh}>Refresh</Button>
        </div>
    );
};
```

## Docker Standards

### Multi-Stage Build for Node.js

```dockerfile
# Multi-stage build for optimal image size
FROM node:18-alpine AS build

WORKDIR /app

# Copy package files
COPY package*.json ./
RUN npm ci --only=production

# Copy source and build
COPY . .
RUN npm run build

# Production stage
FROM node:18-alpine AS production

# Create non-root user
RUN addgroup -g 1001 -S nodejs
RUN adduser -S frontend -u 1001

# Set working directory
WORKDIR /app

# Copy built application
COPY --from=build --chown=frontend:nodejs /app/dist ./dist
COPY --from=build --chown=frontend:nodejs /app/node_modules ./node_modules
COPY --from=build --chown=frontend:nodejs /app/package*.json ./

# Switch to non-root user
USER frontend

# Expose port
EXPOSE 3000

# Health check
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
    CMD curl -f http://localhost:3000/health || exit 1

# Start application
CMD ["node", "dist/server.js"]
```

This comprehensive Node.js/React standards document ensures TrendScount's frontend follows industry best practices while maintaining consistency, security, and performance across the application.