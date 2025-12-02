# STANDARDS-GO.md

## Core Philosophy
**Reliability First**: Social media monitoring requires consistent data collection and processing. The system fails fast on critical operations while implementing graceful degradation for non-essential features, with environment-aware behavior.

## Error Handling Standards

### Error Handling Strategy Matrix

| Category | Production | Development | Testing |
|----------|------------|-------------|------------|
| **Data Ingestion** | Fail Fast + Alert | Fail Fast + Log | Fail Fast + Log |
| **Data Processing** | Retry with Backoff | Fail Fast | Fail Fast |
| **API Operations** | Circuit Breaker | Fail Fast | Mock Response |
| **User Authentication** | Fail Fast | Fail Fast | Fail Fast |
| **Analytics/Metrics** | Degrade + Log | Degrade + Log | Degrade + Log |

### Go Error Implementation Pattern

```go
package errors

import (
    "context"
    "fmt"
    "log/slog"
    "os"
    "time"
)

type ExecutionMode string

const (
    ModeProduction  ExecutionMode = "production"
    ModeDevelopment ExecutionMode = "development" 
    ModeTesting     ExecutionMode = "testing"
)

type ErrorSeverity string

const (
    SeverityCritical ErrorSeverity = "critical"  // Data integrity, authentication
    SeverityHigh     ErrorSeverity = "high"      // API failures, processing errors
    SeverityMedium   ErrorSeverity = "medium"    // Analytics, reporting
    SeverityLow      ErrorSeverity = "low"       // UI updates, logging
)

type TrendScoutError struct {
    Code     string        `json:"code"`
    Message  string        `json:"message"`
    Severity ErrorSeverity `json:"severity"`
    Context  map[string]interface{} `json:"context,omitempty"`
    Wrapped  error         `json:"-"`
}

func (e *TrendScoutError) Error() string {
    if e.Wrapped != nil {
        return fmt.Sprintf("%s: %v", e.Message, e.Wrapped)
    }
    return e.Message
}

func (e *TrendScoutError) Unwrap() error {
    return e.Wrapped
}

// Error constructors
func NewCriticalError(code, message string, err error) *TrendScoutError {
    return &TrendScoutError{
        Code:     code,
        Message:  message,
        Severity: SeverityCritical,
        Wrapped:  err,
    }
}

func NewDegradableError(code, message string, context map[string]interface{}) *TrendScoutError {
    return &TrendScoutError{
        Code:     code,
        Message:  message,
        Severity: SeverityMedium,
        Context:  context,
    }
}
```

### Error Wrapping Best Practices

```go
// Good: Wrap errors with %w at the end for proper error chains
if err := os.Open("settings.txt"); err != nil {
    return fmt.Errorf("launch codes unavailable: %w", err)
}

// Good: Add meaningful context without redundancy
if err := processData(ctx, projectID); err != nil {
    return fmt.Errorf("data processing failed for project %s: %w", projectID, err)
}

// Bad: Redundant error information
if err := os.Open("settings.txt"); err != nil {
    return fmt.Errorf("could not open settings.txt: %w", err)
}
```

### Error Handling at System Boundaries

```go
// Good: Canonicalize errors at RPC boundaries
import (
    "google.golang.org/grpc/codes"
    "google.golang.org/grpc/status"
)

func (*TrendScoutService) ProcessProject(ctx context.Context, req *pb.ProcessRequest) (*pb.ProcessResponse, error) {
    if err := validateRequest(req); err != nil {
        return nil, status.Errorf(codes.InvalidArgument, "invalid request: %v", err)
    }
    
    data, err := fetchSocialMediaData(ctx, req.ProjectId)
    if err != nil {
        return nil, status.Errorf(codes.Internal, "failed to fetch data: %v", err)
    }
    
    return &pb.ProcessResponse{Data: data}, nil
}
```

## Type System Standards

### Domain Types and Interfaces

```go
package types

import (
    "time"
    "github.com/google/uuid"
)

// Domain-specific types
type ProjectID string
type UserID string
type IngestionID string
type Keyword string
type Competitor string
type SentimentScore float64
type EngagementMetric int64

// Type aliases for complex types
type SourceType string

const (
    SourceTwitter SourceType = "twitter"
    SourceReddit  SourceType = "reddit"
    SourceNews    SourceType = "news"
)

type ProcessingStatus string

const (
    StatusPending    ProcessingStatus = "pending"
    StatusProcessing ProcessingStatus = "processing"
    StatusCompleted  ProcessingStatus = "completed"
    StatusFailed     ProcessingStatus = "failed"
)

// Interfaces for dependency injection
type SocialMediaIngester interface {
    IngestData(ctx context.Context, config IngestionConfig) (*RawData, error)
    GetRateLimit(ctx context.Context) (*RateLimit, error)
}

type DataProcessor interface {
    ProcessRawData(ctx context.Context, data *RawData) (*InsightData, error)
    AnalyzeSentiment(ctx context.Context, text string) (*SentimentAnalysis, error)
}

type NotificationService interface {
    SendAlert(ctx context.Context, userID UserID, alert *Alert) error
    SendReport(ctx context.Context, userID UserID, report *Report) error
}
```

### Struct Definitions with Validation

```go
package models

import (
    "time"
    "github.com/go-playground/validator/v10"
)

type Project struct {
    ID          ProjectID   `json:"id" bson:"_id"`
    UserID      UserID      `json:"user_id" bson:"user_id" validate:"required"`
    Name        string      `json:"name" bson:"name" validate:"required,min=1,max=100"`
    Category    string      `json:"category" bson:"category" validate:"required"`
    Keywords    []Keyword   `json:"keywords" bson:"keywords" validate:"required,min=1,max=10"`
    Competitors []Competitor `json:"competitors" bson:"competitors" validate:"max=5"`
    Settings    ProjectSettings `json:"settings" bson:"settings"`
    Status      string      `json:"status" bson:"status" validate:"oneof=active paused"`
    CreatedAt   time.Time   `json:"created_at" bson:"created_at"`
    UpdatedAt   time.Time   `json:"updated_at" bson:"updated_at"`
}

type ProjectSettings struct {
    AlertThreshold    float64       `json:"alert_threshold" bson:"alert_threshold" validate:"min=0,max=1"`
    ReportFrequency   string        `json:"report_frequency" bson:"report_frequency" validate:"oneof=daily weekly"`
    IngestionInterval time.Duration `json:"ingestion_interval" bson:"ingestion_interval"`
}

func (p *Project) Validate() error {
    validate := validator.New()
    return validate.Struct(p)
}
```

## File Organization Standards

### Domain-Driven Structure

```
backend/
├── cmd/                      # Application entry points
│   ├── api-gateway/         # API Gateway service
│   │   └── main.go
│   ├── data-ingestion/      # Data ingestion service
│   │   └── main.go
│   └── data-processing/     # Data processing service
│       └── main.go
│
├── internal/                # Private application code
│   ├── auth/               # Authentication and authorization
│   │   ├── middleware.go
│   │   ├── jwt.go
│   │   └── firebase.go
│   │
│   ├── database/           # Database adapters and repositories
│   │   ├── mongodb/
│   │   │   ├── client.go
│   │   │   ├── projects.go
│   │   │   └── insights.go
│   │   └── repositories/
│   │       ├── project_repo.go
│   │       └── insight_repo.go
│   │
│   ├── ingestion/          # Data ingestion logic
│   │   ├── twitter/
│   │   │   ├── client.go
│   │   │   └── fetcher.go
│   │   ├── reddit/
│   │   │   └── client.go
│   │   └── scheduler.go
│   │
│   ├── processing/         # Data processing and analysis
│   │   ├── sentiment/
│   │   │   ├── analyzer.go
│   │   │   └── nlp_client.go
│   │   ├── keywords/
│   │   │   └── extractor.go
│   │   └── pipeline.go
│   │
│   ├── notification/       # Notification services
│   │   ├── email/
│   │   │   └── sendgrid.go
│   │   ├── alerts.go
│   │   └── reports.go
│   │
│   └── services/          # Business logic services
│       ├── project_service.go
│       ├── user_service.go
│       └── insight_service.go
│
├── pkg/                    # Public library code
│   ├── errors/            # Error handling utilities
│   ├── logger/            # Structured logging
│   ├── metrics/           # Monitoring and metrics
│   └── types/             # Shared types and models
│
├── api/                   # API definitions
│   ├── openapi.yaml       # OpenAPI specification
│   └── handlers/          # HTTP handlers
│       ├── projects.go
│       ├── insights.go
│       └── health.go
│
└── configs/               # Configuration files
    ├── config.go
    └── environments/
        ├── development.yaml
        ├── production.yaml
        └── testing.yaml
```

### File Size and Separation Rules

- **Max file size**: 300 lines for Go files
- **Single Responsibility**: Each file has ONE primary purpose
- **Public API**: Exposed via package documentation
- **Private modules**: Use `internal/` package for private code

## Configuration Standards

### Go Configuration with Validation

```go
package configs

import (
    "os"
    "time"
    "github.com/go-playground/validator/v10"
)

type Config struct {
    Server   ServerConfig   `yaml:"server" validate:"required"`
    Database DatabaseConfig `yaml:"database" validate:"required"`
    Auth     AuthConfig     `yaml:"auth" validate:"required"`
    External ExternalConfig `yaml:"external" validate:"required"`
    Logging  LoggingConfig  `yaml:"logging"`
}

type ServerConfig struct {
    Port            int           `yaml:"port" validate:"min=1,max=65535"`
    Host            string        `yaml:"host" validate:"required"`
    ReadTimeout     time.Duration `yaml:"read_timeout"`
    WriteTimeout    time.Duration `yaml:"write_timeout"`
    ShutdownTimeout time.Duration `yaml:"shutdown_timeout"`
}

type DatabaseConfig struct {
    URI         string `yaml:"uri" validate:"required"`
    Database    string `yaml:"database" validate:"required"`
    MaxPoolSize int    `yaml:"max_pool_size" validate:"min=1"`
    Timeout     time.Duration `yaml:"timeout"`
}

func (c *Config) Validate() error {
    validate := validator.New()
    return validate.Struct(c)
}

func LoadConfig(path string) (*Config, error) {
    config := &Config{}
    
    // Set defaults
    config.Server.Port = getEnvInt("PORT", 8080)
    config.Server.Host = getEnv("HOST", "0.0.0.0")
    config.Server.ReadTimeout = time.Duration(getEnvInt("READ_TIMEOUT", 30)) * time.Second
    
    // Validate configuration
    if err := config.Validate(); err != nil {
        return nil, fmt.Errorf("invalid configuration: %w", err)
    }
    
    return config, nil
}

func getEnv(key, defaultValue string) string {
    if value := os.Getenv(key); value != "" {
        return value
    }
    return defaultValue
}
```

## Naming Conventions

### Go Naming Best Practices

```go
// UPPER_SNAKE_CASE for constants
const (
    MaxRetryAttempts = 3
    DefaultTimeout   = 30 * time.Second
    APIVersion       = "v1"
)

// UpperCamelCase for exported types
type ProjectService struct {
    repository ProjectRepository
    logger     *slog.Logger
}

// lowerCamelCase for unexported types and variables
type projectValidator struct {
    rules []ValidationRule
}

// Functions that return values should have noun-like names
func (c *Config) JobName(key string) (value string, ok bool) {
    // Implementation
}

// Functions that perform actions should have verb-like names
func (c *Config) WriteDetail(w io.Writer) (int64, error) {
    // Implementation
}

// Avoid redundancy in function names
// Good:
func Parse(input string) (*Config, error)

// Bad:
func ParseYAMLConfig(input string) (*Config, error)

// Type-specific functions should append type name
func ParseInt(input string) (int, error)
func ParseInt64(input string) (int64, error)
```

### Interface Naming

```go
// Interfaces should be named with -er suffix when possible
type Processor interface {
    Process(ctx context.Context, data []byte) error
}

type Validator interface {
    Validate(obj interface{}) error
}

// Or describe the capability
type SentimentAnalyzer interface {
    AnalyzeSentiment(ctx context.Context, text string) (*SentimentResult, error)
}
```

## Return Type Standards

### Single Value Return Pattern

```go
// Preferred: Struct return types for complex data
type IngestionResult struct {
    RecordsIngested int           `json:"records_ingested"`
    ProcessingTime  time.Duration `json:"processing_time"`
    NextRun         time.Time     `json:"next_run"`
    Success         bool          `json:"success"`
    ErrorMessages   []string      `json:"error_messages,omitempty"`
}

func ExecuteDataIngestion(ctx context.Context, projectID ProjectID) (*IngestionResult, error) {
    startTime := time.Now()
    
    records, err := ingestSocialMediaData(ctx, projectID)
    if err != nil {
        return nil, fmt.Errorf("ingestion failed: %w", err)
    }
    
    return &IngestionResult{
        RecordsIngested: len(records),
        ProcessingTime:  time.Since(startTime),
        NextRun:         time.Now().Add(15 * time.Minute),
        Success:         true,
    }, nil
}

// For simple cases: Use built-in types with error
func GetProjectKeywords(projectID ProjectID) ([]Keyword, error) {
    project, err := projectRepo.GetByID(projectID)
    if err != nil {
        return nil, err
    }
    return project.Keywords, nil
}
```

## Logging Standards

### Structured JSON Logging

```go
package logger

import (
    "context"
    "log/slog"
    "os"
    "time"
)

type LogContext string

const (
    ContextDataIngestion   LogContext = "data_ingestion"
    ContextDataProcessing  LogContext = "data_processing"
    ContextAPIGateway     LogContext = "api_gateway"
    ContextAuthentication LogContext = "authentication"
    ContextNotification   LogContext = "notification"
    ContextUserManagement LogContext = "user_management"
    ContextSystemHealth   LogContext = "system_health"
)

type Logger struct {
    logger *slog.Logger
}

func NewLogger() *Logger {
    opts := &slog.HandlerOptions{
        Level: slog.LevelInfo,
    }
    
    if os.Getenv("ENVIRONMENT") == "development" {
        opts.Level = slog.LevelDebug
    }
    
    handler := slog.NewJSONHandler(os.Stdout, opts)
    logger := slog.New(handler)
    
    return &Logger{logger: logger}
}

func (l *Logger) LogEvent(
    ctx context.Context,
    level slog.Level,
    event string,
    context LogContext,
    attrs ...slog.Attr,
) {
    baseAttrs := []slog.Attr{
        slog.String("event", event),
        slog.String("context", string(context)),
        slog.String("execution_mode", os.Getenv("EXECUTION_MODE")),
        slog.Time("timestamp", time.Now().UTC()),
    }
    
    // Add request ID from context if available
    if requestID := ctx.Value("request_id"); requestID != nil {
        baseAttrs = append(baseAttrs, slog.String("request_id", requestID.(string)))
    }
    
    allAttrs := append(baseAttrs, attrs...)
    l.logger.LogAttrs(ctx, level, event, allAttrs...)
}
```

### Logging Usage Examples

```go
func (s *IngestionService) ProcessProject(ctx context.Context, projectID ProjectID) error {
    logger := NewLogger()
    
    // Log start of processing
    logger.LogEvent(
        ctx,
        slog.LevelInfo,
        "ingestion_started",
        ContextDataIngestion,
        slog.String("project_id", string(projectID)),
    )
    
    // Process data...
    
    // Log completion
    logger.LogEvent(
        ctx,
        slog.LevelInfo,
        "ingestion_completed",
        ContextDataIngestion,
        slog.String("project_id", string(projectID)),
        slog.Int("records_processed", recordCount),
        slog.Duration("processing_time", time.Since(startTime)),
    )
    
    return nil
}
```

## Testing Standards

### Testing Philosophy

**Integration-Focused + Critical Paths:**
- Test complete user workflows end-to-end
- Comprehensive testing of data processing pipelines
- Focus on API integration over isolated unit tests
- Mock external services (Twitter API, Google NL API)

### Go Testing Structure

```
backend/
├── tests/
│   ├── integration/              # End-to-end workflow tests
│   │   ├── ingestion_test.go    # Full ingestion pipeline
│   │   ├── processing_test.go   # Data processing workflow
│   │   └── api_test.go          # API endpoints
│   │
│   ├── unit/                    # Critical business logic
│   │   ├── sentiment/
│   │   │   └── analyzer_test.go
│   │   └── auth/
│   │       └── middleware_test.go
│   │
│   ├── testdata/               # Test fixtures and mock data
│   │   ├── social_media_posts.json
│   │   ├── sentiment_examples.json
│   │   └── user_projects.json
│   │
│   └── mocks/                  # Generated mocks
│       ├── social_media_client.go
│       └── notification_service.go
```

### Test Naming Conventions

```go
// Good: Descriptive test names with scenario and expectation
func TestIngestionService_ProcessProject_WhenValidData_ShouldReturnSuccess(t *testing.T) {
    // test implementation
}

func TestProjectValidator_Validate_WhenEmptyKeywords_ShouldReturnError(t *testing.T) {
    // test implementation
}

// Use subtests for related scenarios
func TestDataProcessor_AnalyzeSentiment(t *testing.T) {
    tests := []struct {
        name     string
        input    string
        expected SentimentScore
        wantErr  bool
    }{
        {
            name:     "positive_sentiment",
            input:    "I love this product!",
            expected: 0.8,
            wantErr:  false,
        },
        {
            name:     "negative_sentiment", 
            input:    "This is terrible",
            expected: -0.6,
            wantErr:  false,
        },
    }
    
    for _, tt := range tests {
        t.Run(tt.name, func(t *testing.T) {
            result, err := processor.AnalyzeSentiment(context.Background(), tt.input)
            
            if (err != nil) != tt.wantErr {
                t.Errorf("AnalyzeSentiment() error = %v, wantErr %v", err, tt.wantErr)
                return
            }
            
            if !tt.wantErr && result.Score != tt.expected {
                t.Errorf("AnalyzeSentiment() = %v, want %v", result.Score, tt.expected)
            }
        })
    }
}
```

### Test Helper Functions

```go
// Good: Test helpers use t.Helper() and fail fast
func mustAddGameAssets(t *testing.T, dir string) {
    t.Helper()
    if err := os.WriteFile(path.Join(dir, "pak0.pak"), pak0, 0644); err != nil {
        t.Fatalf("Setup failed: could not write pak0 asset: %v", err)
    }
    if err := os.WriteFile(path.Join(dir, "pak1.pak"), pak1, 0644); err != nil {
        t.Fatalf("Setup failed: could not write pak1 asset: %v", err)
    }
}

// Avoid returning errors from test helpers
func setupTestDatabase(t *testing.T) *Database {
    t.Helper()
    db, err := NewTestDatabase()
    if err != nil {
        t.Fatalf("Failed to setup test database: %v", err)
    }
    t.Cleanup(func() {
        if err := db.Close(); err != nil {
            t.Errorf("Failed to close test database: %v", err)
        }
    })
    return db
}
```

### Integration Testing Example

```go
func TestFullIngestionWorkflow(t *testing.T) {
    // Setup test database
    db := setupTestDB(t)
    defer cleanupTestDB(t, db)
    
    // Create test project
    project := &models.Project{
        ID:       "test-project-1",
        UserID:   "test-user-1",
        Keywords: []types.Keyword{"golang", "testing"},
    }
    
    // Mock external APIs
    mockTwitter := &mocks.TwitterClient{}
    mockTwitter.On("FetchTweets", mock.Anything, project.Keywords).
        Return(loadTestData("twitter_responses.json"), nil)
    
    // Execute ingestion
    service := ingestion.NewService(db, mockTwitter)
    result, err := service.IngestProject(context.Background(), project.ID)
    
    // Verify results
    assert.NoError(t, err)
    assert.Equal(t, 50, result.RecordsIngested)
    
    // Verify data stored in database
    rawData, err := db.GetRawData(project.ID)
    assert.NoError(t, err)
    assert.Len(t, rawData, 50)
}
```

## Import Standards

### Go Import Organization

```go
package main

import (
    // Standard library (alphabetical)
    "context"
    "fmt"
    "log/slog"
    "net/http"
    "os"
    "time"

    // Third-party packages (alphabetical)
    "github.com/gin-gonic/gin"
    "github.com/go-playground/validator/v10"
    "go.mongodb.org/mongo-driver/mongo"

    // Local packages (alphabetical, grouped by domain)
    "github.com/trendscount/backend/internal/auth"
    "github.com/trendscount/backend/internal/database"
    "github.com/trendscount/backend/pkg/logger"
    "github.com/trendscount/backend/pkg/types"
)
```

### Import Organization Rules

- **Standard library first**: Built-in packages
- **Third-party second**: External packages
- **Local imports last**: Project modules
- **Alphabetical within groups**: For consistency
- **Group separation**: Blank lines between import groups

## Performance and Concurrency

### Context Usage

```go
// Always pass context as first parameter
func ProcessData(ctx context.Context, projectID string, data []byte) error {
    // Check for cancellation
    select {
    case <-ctx.Done():
        return ctx.Err()
    default:
    }
    
    // Use context with timeouts for external calls
    ctx, cancel := context.WithTimeout(ctx, 30*time.Second)
    defer cancel()
    
    return externalAPI.Call(ctx, data)
}

// Add request ID to context for tracing
func AddRequestID(ctx context.Context, requestID string) context.Context {
    return context.WithValue(ctx, "request_id", requestID)
}
```

### Goroutine Patterns

```go
// Worker pool pattern for concurrent processing
func (s *ProcessingService) ProcessBatch(ctx context.Context, items []Item) error {
    const numWorkers = 5
    
    jobs := make(chan Item, len(items))
    results := make(chan error, len(items))
    
    // Start workers
    for i := 0; i < numWorkers; i++ {
        go func() {
            for item := range jobs {
                select {
                case <-ctx.Done():
                    results <- ctx.Err()
                    return
                case results <- s.processItem(ctx, item):
                }
            }
        }()
    }
    
    // Send jobs
    for _, item := range items {
        jobs <- item
    }
    close(jobs)
    
    // Collect results
    var errors []error
    for i := 0; i < len(items); i++ {
        if err := <-results; err != nil {
            errors = append(errors, err)
        }
    }
    
    if len(errors) > 0 {
        return fmt.Errorf("processing failed: %v", errors)
    }
    
    return nil
}
```

## Security Standards

### Input Validation

```go
// Validate all inputs at API boundaries
func (h *ProjectHandler) CreateProject(c *gin.Context) {
    var req CreateProjectRequest
    if err := c.ShouldBindJSON(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": "invalid request format"})
        return
    }
    
    // Validate business rules
    if err := validateProjectRequest(&req); err != nil {
        c.JSON(http.StatusBadRequest, gin.H{"error": err.Error()})
        return
    }
    
    // Sanitize inputs
    req.Name = html.EscapeString(strings.TrimSpace(req.Name))
    
    // Process request...
}

func validateProjectRequest(req *CreateProjectRequest) error {
    if len(req.Name) == 0 || len(req.Name) > 100 {
        return errors.New("project name must be between 1 and 100 characters")
    }
    
    if len(req.Keywords) == 0 || len(req.Keywords) > 10 {
        return errors.New("must provide between 1 and 10 keywords")
    }
    
    return nil
}
```

### SQL Injection Prevention

```go
// Always use parameterized queries
func (r *ProjectRepository) GetProjectsByUser(ctx context.Context, userID string) ([]Project, error) {
    query := `
        SELECT id, name, keywords, created_at 
        FROM projects 
        WHERE user_id = $1 AND deleted_at IS NULL
        ORDER BY created_at DESC
    `
    
    rows, err := r.db.QueryContext(ctx, query, userID)
    if err != nil {
        return nil, fmt.Errorf("failed to query projects: %w", err)
    }
    defer rows.Close()
    
    var projects []Project
    for rows.Next() {
        var p Project
        if err := rows.Scan(&p.ID, &p.Name, &p.Keywords, &p.CreatedAt); err != nil {
            return nil, fmt.Errorf("failed to scan project: %w", err)
        }
        projects = append(projects, p)
    }
    
    return projects, rows.Err()
}
```

This comprehensive Go standards document ensures TrendScount's backend services follow industry best practices while maintaining consistency across the codebase. The standards emphasize reliability, performance, and maintainability - crucial for a social media monitoring platform.