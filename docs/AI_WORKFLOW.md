# AI_WORKFLOW.md - AI-Assisted Development for TrendScout

## Overview

This document outlines AI-assisted development workflows for TrendScout, a social media monitoring platform built with Go backend, React frontend, and Google Cloud Platform infrastructure.

## Core AI Development Principles

### 1. Context-Aware Development
- **Always provide full context** - Include relevant files, error messages, and system state
- **Reference architecture** - Link AI assistance to project architecture and standards
- **Maintain consistency** - Ensure AI-generated code follows established patterns

### 2. Incremental Enhancement
- **Build iteratively** - Use AI for incremental improvements rather than complete rewrites
- **Validate frequently** - Test AI-generated code at each step
- **Document decisions** - Record AI-assisted design decisions for future reference

### 3. Quality Gates
- **Code review AI output** - Never deploy AI-generated code without review
- **Test thoroughly** - AI-generated code requires comprehensive testing
- **Follow standards** - Ensure AI output adheres to STANDARDS.md

## AI-Assisted Development Workflows

### 1. Feature Development Workflow

#### Phase 1: Planning & Design
```bash
# Use AI for feature planning
/analyze @docs/project_architecture.md --focus feature_design
"Design a real-time alert system for sentiment spikes"

# Generate technical specifications
/design feature --type backend --component notification_service
"Create API design for real-time sentiment alerts with WebSocket support"
```

**AI Inputs Required:**
- Feature requirements and user stories
- Current architecture documentation
- Integration points and dependencies
- Performance and scalability requirements

**AI Outputs Expected:**
- Technical design documents
- API specifications
- Database schema changes
- Integration patterns

#### Phase 2: Implementation
```bash
# Generate Go service structure
/implement service --type go --name alert_service
"Create a microservice for real-time sentiment alerts with WebSocket support"

# Generate React components
/implement component --type react --name AlertNotification
"Create a notification component that displays real-time sentiment alerts"

# Generate API handlers
/implement api --type rest --resource alerts
"Create CRUD endpoints for alert management with validation"
```

**AI Best Practices for Implementation:**
- Provide existing code patterns as examples
- Reference similar implementations in the codebase
- Specify error handling requirements
- Include logging and monitoring patterns

#### Phase 3: Testing & Validation
```bash
# Generate comprehensive tests
/test generate --type integration --feature alert_service
"Create integration tests for the alert service including WebSocket connections"

# Performance testing
/test performance --component notification_pipeline
"Generate load tests for notification pipeline with 1000 concurrent alerts"
```

### 2. Bug Fix Workflow

#### Problem Investigation
```bash
# Analyze error patterns
/troubleshoot error --service data_processing
"Analyze intermittent sentiment analysis failures with error logs"

# Root cause analysis
/analyze logs --timeframe "last 24h" --service ingestion
"Find patterns in ingestion service failures affecting Twitter data collection"
```

**Investigation Template:**
```
Problem Description: [Clear description of the issue]
Environment: [Production/Development/Testing]
Affected Services: [List of microservices involved]
Error Messages: [Complete error logs]
Reproduction Steps: [How to reproduce the issue]
Impact Assessment: [User impact and business impact]
```

#### Solution Development
```bash
# Generate fix with error handling
/fix error --type go --component sentiment_analyzer
"Fix sentiment analysis timeout errors with circuit breaker pattern"

# Implement monitoring improvements
/implement monitoring --service data_processing
"Add health checks and metrics for sentiment analysis pipeline"
```

### 3. Code Review Workflow

#### AI-Assisted Code Review
```bash
# Security review
/review security --files "internal/auth/*.go"
"Review authentication middleware for security vulnerabilities"

# Performance review
/review performance --component data_ingestion
"Analyze data ingestion service for performance bottlenecks"

# Architecture compliance
/review architecture --files "cmd/api-gateway/"
"Ensure API gateway follows microservices patterns from architecture docs"
```

**Code Review Checklist for AI:**
- [ ] Follows STANDARDS.md conventions
- [ ] Proper error handling implementation
- [ ] Logging and monitoring integration
- [ ] Security best practices
- [ ] Performance considerations
- [ ] Test coverage adequacy

### 4. Refactoring Workflow

#### Large-Scale Refactoring
```bash
# Analyze technical debt
/analyze debt --scope backend
"Identify technical debt in backend services and prioritize refactoring"

# Plan refactoring strategy
/refactor plan --component user_service
"Create refactoring plan for user service to improve maintainability"

# Execute incremental refactoring
/refactor implement --type gradual --component database_layer
"Refactor database layer to use repository pattern with backward compatibility"
```

## AI Integration Patterns

### 1. Google Cloud AI Services Integration

#### Natural Language API Integration
```go
// Use AI to generate cloud service integrations
type SentimentAnalyzer struct {
    client *language.Client
    logger *slog.Logger
}

func (s *SentimentAnalyzer) AnalyzeSentiment(ctx context.Context, text string) (*SentimentResult, error) {
    // AI-generated implementation with proper error handling
    req := &languagepb.AnalyzeSentimentRequest{
        Document: &languagepb.Document{
            Source: &languagepb.Document_Content{
                Content: text,
            },
            Type: languagepb.Document_PLAIN_TEXT,
        },
        EncodingType: languagepb.EncodingType_UTF8,
    }
    
    // Circuit breaker pattern for external API calls
    result, err := s.executeWithCircuitBreaker(ctx, func() (*languagepb.AnalyzeSentimentResponse, error) {
        return s.client.AnalyzeSentiment(ctx, req)
    })
    
    if err != nil {
        s.logger.LogAttrs(ctx, slog.LevelError, "sentiment_analysis_failed",
            slog.String("text_length", fmt.Sprintf("%d", len(text))),
            slog.String("error", err.Error()),
        )
        return nil, fmt.Errorf("sentiment analysis failed: %w", err)
    }
    
    return &SentimentResult{
        Score:     result.DocumentSentiment.Score,
        Magnitude: result.DocumentSentiment.Magnitude,
        Language:  result.Language,
    }, nil
}
```

### 2. Frontend AI Integration Patterns

#### Real-time Data Visualization
```typescript
// AI-generated React component with real-time updates
interface SentimentDashboardProps {
  projectId: string;
  refreshInterval?: number;
}

export function SentimentDashboard({ projectId, refreshInterval = 30000 }: SentimentDashboardProps) {
  const [sentimentData, setSentimentData] = useState<SentimentData[]>([]);
  const [isLoading, setIsLoading] = useState(true);
  const [error, setError] = useState<string | null>(null);

  // AI-generated custom hook for real-time data
  const { data, error: wsError } = useWebSocket(`/ws/sentiment/${projectId}`, {
    onMessage: (data) => {
      setSentimentData(prev => [...prev, data].slice(-100)); // Keep last 100 points
    },
    onError: (error) => {
      logger.log(LogLevel.ERROR, 'websocket_error', LogContext.API_REQUEST, { error });
    },
  });

  // AI-generated chart configuration
  const chartConfig = useMemo(() => ({
    data: sentimentData,
    margin: { top: 20, right: 30, left: 20, bottom: 5 },
    xAxis: { dataKey: 'timestamp', type: 'category' },
    yAxis: { domain: [-1, 1] },
    tooltip: {
      labelFormatter: (value: string) => formatDate(new Date(value)),
      formatter: (value: number) => [value.toFixed(3), 'Sentiment Score'],
    },
  }), [sentimentData]);

  return (
    <Card className="w-full">
      <CardHeader>
        <h3 className="text-lg font-semibold">Real-time Sentiment Analysis</h3>
      </CardHeader>
      <CardContent>
        {isLoading ? (
          <LoadingSpinner />
        ) : error ? (
          <ErrorMessage message={error} onRetry={() => window.location.reload()} />
        ) : (
          <ResponsiveContainer width="100%" height={400}>
            <LineChart {...chartConfig}>
              <XAxis dataKey="timestamp" />
              <YAxis domain={[-1, 1]} />
              <CartesianGrid strokeDasharray="3 3" />
              <Tooltip {...chartConfig.tooltip} />
              <Line 
                type="monotone" 
                dataKey="score" 
                stroke="#8884d8" 
                strokeWidth={2}
                dot={false}
              />
            </LineChart>
          </ResponsiveContainer>
        )}
      </CardContent>
    </Card>
  );
}
```

## AI Prompt Templates

### 1. Feature Implementation Template
```
Context: TrendScout social media monitoring platform
Architecture: Microservices on Google Cloud Platform
Backend: Go with Gin framework
Frontend: React with TypeScript
Database: MongoDB Atlas

Task: [Specific feature to implement]
Requirements:
- [Functional requirements]
- [Non-functional requirements]
- [Integration requirements]

Constraints:
- Follow STANDARDS.md conventions
- Include comprehensive error handling
- Add structured logging
- Include unit and integration tests
- Consider performance implications

Current relevant code:
[Provide relevant existing code snippets]

Please implement: [Specific implementation request]
```

### 2. Debugging Template
```
Context: TrendScout production issue
Environment: [Production/Development/Testing]
Service: [Affected service name]

Problem:
- Description: [Clear problem description]
- Symptoms: [Observable symptoms]
- Impact: [Business and user impact]
- Frequency: [How often it occurs]

Evidence:
- Error logs: [Complete error messages]
- Metrics: [Performance metrics if available]
- Timeline: [When did it start occurring]

System state:
- Recent deployments: [Any recent changes]
- Traffic patterns: [Current load patterns]
- Dependencies: [External service status]

Please analyze and provide:
1. Root cause analysis
2. Immediate mitigation steps
3. Long-term solution
4. Prevention measures
```

### 3. Code Review Template
```
Context: TrendScout code review
Files to review: [List of files]
Change type: [Feature/Bug fix/Refactoring]

Review criteria:
- Architecture compliance (see @docs/project_architecture.md)
- Code standards (see @STANDARDS.md)
- Security considerations
- Performance implications
- Test coverage
- Error handling
- Logging and monitoring

Please provide:
1. Overall assessment
2. Specific issues and recommendations
3. Security concerns
4. Performance considerations
5. Suggestions for improvement
```

## AI Tool Integration

### 1. Development Environment Setup
```bash
# Configure AI tools for TrendScout development
export TRENDSCOUNT_PROJECT_ROOT="/path/to/trendscount"
export AI_CONTEXT_FILES="STANDARDS.md,docs/project_architecture.md,docs/technical_stack.md"

# Set up AI-assisted development aliases
alias ai-implement="claude-code implement --project trendscount"
alias ai-review="claude-code review --standards STANDARDS.md"
alias ai-test="claude-code test --coverage 80"
```

### 2. Continuous Integration with AI
```yaml
# .github/workflows/ai-assisted-review.yml
name: AI-Assisted Code Review
on:
  pull_request:
    types: [opened, synchronize]

jobs:
  ai-review:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v3
      - name: AI Code Review
        uses: claude-code/review-action@v1
        with:
          standards-file: 'STANDARDS.md'
          architecture-docs: 'docs/'
          focus-areas: 'security,performance,maintainability'
          output-format: 'pr-comment'
```

## Quality Assurance with AI

### 1. Automated Testing Generation
```bash
# Generate comprehensive test suites
/test generate --component user_service --coverage 90
"Generate unit and integration tests for user service with 90% coverage"

# Generate performance tests
/test performance --endpoint "/api/v1/projects/{id}/analytics"
"Create load tests for analytics endpoint with 1000 concurrent requests"

# Generate security tests
/test security --component auth_middleware
"Generate security tests for authentication middleware including JWT validation"
```

### 2. Documentation Generation
```bash
# Generate API documentation
/document api --format openapi --service api_gateway
"Generate OpenAPI 3.0 documentation for all API endpoints"

# Generate architecture documentation
/document architecture --component data_processing
"Create detailed documentation for data processing pipeline architecture"

# Generate deployment guides
/document deployment --platform gcp --environment production
"Create step-by-step deployment guide for Google Cloud Platform"
```

## Best Practices Summary

### Do's
✅ Always provide complete context when asking for AI assistance
✅ Use AI for iterative development and incremental improvements
✅ Validate AI-generated code through testing and code review
✅ Follow established patterns and standards from the codebase
✅ Use AI for documentation and test generation
✅ Leverage AI for debugging and troubleshooting complex issues

### Don'ts
❌ Deploy AI-generated code without thorough review and testing
❌ Use AI to bypass established development processes
❌ Generate code without understanding the underlying logic
❌ Ignore security and performance considerations
❌ Skip documentation for AI-assisted implementations
❌ Use AI as a replacement for understanding business requirements

### AI Assistance Escalation

1. **Level 1**: Simple code generation and basic debugging
2. **Level 2**: Feature implementation and integration patterns
3. **Level 3**: Architecture decisions and complex problem solving
4. **Level 4**: Performance optimization and security hardening

Each level requires increasingly more context and human oversight to ensure quality and maintainability.