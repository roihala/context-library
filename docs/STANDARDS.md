# STANDARDS.md

## Core Philosophy
**Safety First**: We'd rather miss opportunities than execute bad trades. The system fails fast on critical operations while attempting self-healing where safe, with environment-aware behavior.

## Error Handling Standards

### Error Handling Strategy Matrix

| Category | Live Mode | Backtest Mode | Demo Mode |
|----------|-----------|---------------|-----------|
| **Critical Operations** | Fail Fast + Alert | Fail Fast + Log | Fail Fast + Log |
| **Data Integrity** | Fail Fast | Fail Fast | Fail Fast |
| **Market Data** | Fail Fast | Degrade to Cache | Degrade to Cache |
| **Signal Validation** | Fail Fast | Fail Fast | Fail Fast |
| **Analytics/Metrics** | Degrade + Log | Degrade + Log | Degrade + Log |

### Error Implementation Pattern

```python
from typing import Protocol, TypeVar, Generic
from enum import Enum
import os

class ExecutionMode(Enum):
    LIVE = "live"
    BACKTEST = "backtest"  
    DEMO = "demo"

class ErrorSeverity(Enum):
    CRITICAL = "critical"  # Trading operations, money at risk
    HIGH = "high"          # Data integrity, signal processing
    MEDIUM = "medium"      # Analytics, non-critical features
    LOW = "low"            # UI updates, logging

class TradingError(Exception):
    """Base exception for all trading operations"""
    severity: ErrorSeverity = ErrorSeverity.HIGH
    
class CriticalTradingError(TradingError):
    """Errors that must halt execution"""
    severity = ErrorSeverity.CRITICAL

class DegradableError(TradingError):
    """Errors that allow fallback behavior"""
    severity = ErrorSeverity.MEDIUM

# Usage Example
def process_trading_signal(signal: Signal) -> ExecutionResult:
    mode = ExecutionMode(os.getenv("EXECUTION_MODE", "demo"))
    
    # Critical validation - always fail fast
    if not signal.ticker or not signal.action:
        raise CriticalTradingError("Invalid signal: missing required fields")
    
    # Market data - environment aware
    try:
        market_data = fetch_market_data(signal.ticker)
    except MarketDataError as e:
        if mode == ExecutionMode.LIVE:
            raise CriticalTradingError(f"Cannot trade without market data: {e}")
        else:
            logger.warning(f"Using cached data in {mode.value} mode")
            market_data = get_cached_data(signal.ticker)
    
    # Self-healing with retry logic
    return execute_with_retry(signal, market_data, max_retries=3)
```

## Type System Standards

### Full Type Coverage Requirements

```python
from typing import NewType, Final, Protocol, TypeAlias, Literal
from decimal import Decimal

# Domain-specific types
Ticker = NewType('Ticker', str)
Price = NewType('Price', Decimal)
Quantity = NewType('Quantity', int)
OrderId = NewType('OrderId', str)
Timestamp = NewType('Timestamp', float)

# Type aliases for complex types
SignalType: TypeAlias = Literal['OPEN', 'CLOSE', 'SCALE_IN', 'SCALE_OUT']
SetupGroup: TypeAlias = Literal['BREAKOUT', 'REVERSAL', 'CONTINUATION']

# Protocol definitions for duck typing with type safety
class MarketDataProvider(Protocol):
    """Protocol for any market data source"""
    def get_ohlcv(
        self, 
        ticker: Ticker, 
        timeframe: str,
        limit: int = 100
    ) -> DataFrame: ...
    
    def get_current_price(self, ticker: Ticker) -> Price: ...

class BrokerProtocol(Protocol):
    """Protocol for any broker integration"""
    def execute_order(
        self,
        ticker: Ticker,
        quantity: Quantity,
        action: SignalType
    ) -> OrderId: ...
    
    def get_positions(self) -> List[Position]: ...

# Every function must have complete type hints
def calculate_position_size(
    account_value: Decimal,
    risk_percent: Decimal,
    entry_price: Price,
    stop_loss_price: Price
) -> Quantity:
    """Calculate position size based on risk parameters"""
    risk_amount = account_value * (risk_percent / 100)
    price_risk = abs(entry_price - stop_loss_price)
    return Quantity(int(risk_amount / price_risk))
```

## File Organization Standards

### Domain-Driven Structure

```
src/
├── core/                  # Pure business logic, no external dependencies
│   ├── models/           # Domain models
│   │   ├── signal.py
│   │   ├── position.py
│   │   └── strategy.py
│   ├── rules/           # Business rules and validations
│   │   ├── risk_management.py
│   │   └── signal_validation.py
│   └── calculations/    # Pure functions for calculations
│       ├── position_sizing.py
│       └── technical_indicators.py
│
├── adapters/            # External integrations
│   ├── brokers/        # Broker API integrations
│   │   ├── protocols.py    # Broker protocols
│   │   ├── alpaca.py
│   │   └── schwab.py
│   ├── market_data/    # Data provider integrations
│   │   ├── protocols.py
│   │   └── providers/
│   └── persistence/    # Database adapters
│       ├── supabase_adapter.py
│       └── cache_adapter.py
│
├── application/        # Use cases and orchestration
│   ├── services/      # Application services
│   │   ├── signal_processor.py
│   │   └── order_executor.py
│   ├── workflows/     # Multi-step workflows
│   │   ├── entry_workflow.py
│   │   └── exit_workflow.py
│   └── event_handlers/ # Event-driven handlers
│       └── pubsub_handlers.py
│
├── infrastructure/    # Framework and configuration
│   ├── config/       # Settings and configuration
│   │   ├── settings.py     # Pydantic settings
│   │   └── constants.py    # System constants
│   ├── logging/      # Logging configuration
│   └── monitoring/   # Metrics and monitoring
│
└── interfaces/       # Entry points
    ├── api/         # REST API if needed
    ├── cli/         # Command-line interfaces
    └── workers/     # Background workers
```

### File Size and Separation Rules

- **Max file size**: 400 lines (excluding tests)
- **Single Responsibility**: Each file has ONE primary purpose
- **Public API**: Exposed via `__init__.py` with `__all__`
- **Private modules**: Prefix with underscore for internal use

## Configuration Standards

### Settings with Validation (Pydantic)

```python
# infrastructure/config/settings.py
from pydantic import BaseSettings, Field, validator
from typing import List, Dict, Literal
from decimal import Decimal

class TradingSettings(BaseSettings):
    """Trading system configuration with validation"""
    
    # Risk Management
    max_position_size: Decimal = Field(
        default=Decimal("10000"),
        description="Maximum position size in USD",
        ge=Decimal("0")
    )
    max_risk_per_trade: Decimal = Field(
        default=Decimal("2.0"),
        description="Maximum risk per trade as percentage",
        ge=Decimal("0.1"),
        le=Decimal("10.0")
    )
    
    # Broker Configuration  
    supported_brokers: List[str] = Field(
        default=["alpaca", "schwab"],
        description="List of enabled brokers"
    )
    default_broker: str = Field(
        default="alpaca",
        description="Default broker for execution"
    )
    
    # System Behavior
    execution_mode: Literal["live", "backtest", "demo"] = Field(
        default="demo",
        description="System execution mode"
    )
    retry_config: Dict[str, int] = Field(
        default={"max_attempts": 3, "backoff_seconds": 5}
    )
    
    @validator("default_broker")
    def validate_default_broker(cls, v, values):
        if "supported_brokers" in values and v not in values["supported_brokers"]:
            raise ValueError(f"Default broker {v} not in supported brokers")
        return v
    
    class Config:
        env_prefix = "TRADING_"
        env_file = ".env"
        case_sensitive = False

# Constants that never change
class SystemConstants:
    """Immutable system constants"""
    
    # Message Types
    SIGNAL_TYPES: Final[List[str]] = ["OPEN", "CLOSE", "SCALE_IN", "SCALE_OUT"]
    
    # Timeframes
    SUPPORTED_TIMEFRAMES: Final[Dict[str, int]] = {
        "1m": 1,
        "5m": 5,
        "15m": 15,
        "1h": 60,
        "1d": 1440
    }
    
    # System Limits
    MAX_RETRY_ATTEMPTS: Final[int] = 5
    CACHE_TTL_SECONDS: Final[int] = 300
    
    # PubSub Topics
    class Topics:
        SIGNAL_DETECTED: Final[str] = "signal-detected"
        ORDER_EXECUTED: Final[str] = "order-executed"
        ERROR_OCCURRED: Final[str] = "error-occurred"
```

## Return Type Standards

### Single Value Return Pattern

**Principle**: Functions should return single, well-defined types rather than complex dictionaries or tuples.

```python
# ❌ AVOID: Complex dictionary returns
def execute_trade(signal: Signal) -> Dict[str, Any]:
    # Returns messy dictionary
    return {
        "success": True,
        "order_id": "123",
        "fill_price": Decimal("100.50"),
        "filled_quantity": 100,
        "timestamp": datetime.now(),
        "broker_response": {...}
    }

# ✅ PREFERRED: Dataclass/Model return
from dataclasses import dataclass
from typing import Optional

@dataclass
class TradeExecutionResult:
    """Single, typed return value for trade execution"""
    order_id: OrderId
    fill_price: Price
    filled_quantity: Quantity
    timestamp: datetime
    success: bool = True
    error_message: Optional[str] = None

def execute_trade(signal: Signal) -> TradeExecutionResult:
    # Returns typed, documented object
    return TradeExecutionResult(
        order_id=OrderId("123"),
        fill_price=Price(Decimal("100.50")),
        filled_quantity=Quantity(100),
        timestamp=datetime.now()
    )

# ✅ ALSO GOOD: Simple primitive returns
def calculate_position_size(account: Decimal, risk: Decimal) -> Quantity:
    # Single primitive return
    return Quantity(int(account * risk / 100))

# ✅ FOR ERRORS: Use Optional for simple cases
from typing import Optional

def get_market_price(ticker: Ticker) -> Optional[Price]:
    """Returns Price or None if unavailable"""
    try:
        return Price(fetch_price(ticker))
    except MarketDataError:
        return None
```

### When Multiple Values Are Needed

```python
# If you MUST return multiple values, use a named type
@dataclass
class SignalAnalysis:
    """Groups related analysis results"""
    is_valid: bool
    confidence_score: float
    risk_assessment: RiskLevel
    suggested_position: Quantity

def analyze_signal(signal: Signal) -> SignalAnalysis:
    """Returns single object with multiple related fields"""
    # Analysis logic...
    return SignalAnalysis(
        is_valid=True,
        confidence_score=0.85,
        risk_assessment=RiskLevel.MEDIUM,
        suggested_position=Quantity(100)
    )
```

## Logging Standards

### Structured JSON Logging

```python
import json
import logging
from datetime import datetime
from typing import Any, Dict
from enum import Enum

class LogContext(Enum):
    """Standardized logging contexts"""
    SIGNAL_PROCESSING = "signal_processing"
    ORDER_EXECUTION = "order_execution"
    RISK_MANAGEMENT = "risk_management"
    MARKET_DATA = "market_data"
    BROKER_INTEGRATION = "broker_integration"
    EXIT_STRATEGY = "exit_strategy"
    BACKTEST = "backtest"
    ERROR_RECOVERY = "error_recovery"

def log_event(level: str, event: str, context: LogContext, **data: Any) -> None:
    """Log key events as structured JSON"""
    log_entry = {
        "timestamp": datetime.utcnow().isoformat(),
        "level": level,
        "event": event,
        "context": context.value,
        "execution_mode": os.getenv("EXECUTION_MODE", "demo"),
        **data
    }
    logger = logging.getLogger(__name__)
    getattr(logger, level.lower())(json.dumps(log_entry))

# Usage Examples
def process_signal(signal: Signal):
    # Log signal receipt
    log_event(
        "INFO", 
        "signal_received", 
        LogContext.SIGNAL_PROCESSING,
        ticker=signal.ticker,
        action=signal.action,
        quantity=signal.quantity
    )
    
    # Log trade execution
    log_event(
        "INFO",
        "trade_executed",
        LogContext.ORDER_EXECUTION,
        order_id="123",
        fill_price=100.50,
        filled_quantity=100
    )
```

### What to Log (Key Events Only)

- **Trade signals** (received, validated, executed)
- **Order events** (placed, filled, cancelled)
- **Errors and exceptions** with full context
- **State changes** (position opened/closed)
- **Risk limit breaches**
- **System startup/shutdown**

### Log Levels (Flexible by Environment)

- **Development**: All levels available for debugging
- **Demo**: INFO and above for normal operation
- **Live**: WARNING and above (unless debugging active)
- **Backtest**: Configurable per run based on needs

Environment determines verbosity, not hard-coded rules.

## Test File Handling Standards

### Local Test Helper Files

**Principle**: Test-generated files should be created in the same directory as the test file, not scattered across the filesystem.

```python
# ✅ PREFERRED: Local test directory helpers
import os
from pathlib import Path
from contextlib import contextmanager
import tempfile
import shutil

class TestFileHelper:
    """Helper for managing test files in local test directory"""
    
    @staticmethod
    def get_test_dir(test_file: str) -> Path:
        """Get directory where test file is located"""
        return Path(test_file).parent
    
    @staticmethod
    @contextmanager
    def temp_test_file(test_file: str, filename: str, cleanup: bool = None):
        """Create temp file in same directory as test"""
        if cleanup is None:
            cleanup = not os.getenv("DEBUG_TESTS", False)
        
        test_dir = TestFileHelper.get_test_dir(test_file)
        temp_path = test_dir / filename
        
        try:
            yield temp_path
        finally:
            if cleanup and temp_path.exists():
                temp_path.unlink()
            elif not cleanup and temp_path.exists():
                print(f"DEBUG: Test file kept at {temp_path}")
    
    @staticmethod
    @contextmanager
    def temp_test_dir(test_file: str, dirname: str = "test_output", cleanup: bool = None):
        """Create temp directory in same location as test"""
        if cleanup is None:
            cleanup = not os.getenv("DEBUG_TESTS", False)
        
        test_dir = TestFileHelper.get_test_dir(test_file)
        temp_dir = test_dir / dirname
        temp_dir.mkdir(exist_ok=True)
        
        try:
            yield temp_dir
        finally:
            if cleanup and temp_dir.exists():
                shutil.rmtree(temp_dir)

# Usage in tests
def test_backtest_creates_output():
    """Test that backtest generates output files"""
    
    # Creates file in same directory as test
    with TestFileHelper.temp_test_file(__file__, "backtest_output.json") as output_path:
        # Run backtest
        result = run_backtest(
            strategy=strategy,
            output_path=output_path
        )
        
        # Verify file was created
        assert output_path.exists()
        
        # Read and verify content
        with open(output_path) as f:
            data = json.load(f)
            assert data["success"] is True
    
    # File automatically cleaned up after test
```

### Test File Patterns

```python
# Standard patterns for test files
class TestFilePatterns:
    """Standard naming patterns for test-generated files"""
    
    @staticmethod
    def snapshot_file(test_name: str, timestamp: datetime) -> str:
        """Pattern: test_name_YYYYMMDD_HHMMSS_snapshot.json"""
        return f"{test_name}_{timestamp:%Y%m%d_%H%M%S}_snapshot.json"
    
    @staticmethod
    def debug_output(test_name: str, iteration: int) -> str:
        """Pattern: test_name_iter_001_debug.log"""
        return f"{test_name}_iter_{iteration:03d}_debug.log"
    
    @staticmethod
    def performance_result(test_name: str) -> str:
        """Pattern: test_name_perf.csv"""
        return f"{test_name}_perf.csv"
```

## Testing Standards

### Testing Philosophy

**Behavior-Driven + Critical Paths:**
- Test user scenarios and workflows
- Comprehensive testing of money-touching code
- Skip trivial getters/setters
- Focus on integration over unit tests

### Test Organization

```
tests/
├── unit/                      # Mirrors src/ structure
│   ├── core/
│   │   ├── models/
│   │   │   └── test_signal.py
│   │   └── rules/
│   │       └── test_risk_management.py
│   └── adapters/
│       └── brokers/
│           └── test_alpaca.py
│
├── integration/              # Feature-based organization
│   ├── signal_processing/
│   │   ├── test_discord_to_execution.py
│   │   └── test_signal_validation_flow.py
│   ├── order_execution/
│   │   ├── test_broker_order_flow.py
│   │   └── test_position_management.py
│   ├── exit_strategies/
│   │   ├── test_exit_trigger_detection.py
│   │   └── test_setup_group_strategies.py
│   └── backtesting/
│       └── test_backtest_execution.py
│
├── builders/                # Test data builders
│   ├── signal_builder.py
│   ├── market_data_builder.py
│   └── backtest_result_builder.py
│
└── mocks/                   # Internal object mocks
    ├── trade_signal.py
    ├── exit_reason.py
    └── market_data.py
```

### Mocking Strategy

**Mock Internal Objects:**
```python
# tests/mocks/trade_signal.py
from decimal import Decimal
from datetime import datetime

class MockTradeSignal:
    @classmethod
    def build(cls, **overrides):
        defaults = {
            "ticker": "AAPL",
            "action": "OPEN",
            "quantity": 100,
            "entry_price": Decimal("100.00"),
            "stop_loss": Decimal("98.00"),
            "timestamp": datetime.now()
        }
        return TradeSignal(**{**defaults, **overrides})

# tests/mocks/exit_reason.py  
class MockExitReason:
    @classmethod
    def stop_loss(cls):
        return ExitReason(
            type="STOP_LOSS",
            price=Decimal("95.00"),
            timestamp=datetime.now()
        )
    
    @classmethod
    def take_profit(cls):
        return ExitReason(
            type="TAKE_PROFIT",
            price=Decimal("105.00"),
            timestamp=datetime.now()
        )
```

### Test Data Builders

```python
# tests/builders/signal_builder.py
from decimal import Decimal
from datetime import datetime

class SignalBuilder:
    def __init__(self):
        self.signal = {
            "ticker": "TEST",
            "action": "OPEN",
            "quantity": 100,
            "entry_price": Decimal("100.00"),
            "timestamp": datetime.now()
        }
    
    def with_ticker(self, ticker: str):
        self.signal["ticker"] = ticker
        return self
    
    def with_stop_loss(self, price: Decimal):
        self.signal["stop_loss"] = price
        return self
    
    def with_take_profit(self, price: Decimal):
        self.signal["take_profit"] = price
        return self
    
    def build(self) -> TradeSignal:
        return TradeSignal(**self.signal)

# tests/builders/market_data_builder.py
class MarketDataBuilder:
    def __init__(self):
        self.periods = 100
        self.base_price = 100.0
    
    def with_trend(self, direction: str = "up"):
        """Create trending data"""
        self.trend = direction
        return self
    
    def with_periods(self, periods: int):
        self.periods = periods
        return self
    
    def build(self) -> pd.DataFrame:
        if hasattr(self, 'trend') and self.trend == "up":
            prices = [self.base_price + i * 0.5 for i in range(self.periods)]
        elif hasattr(self, 'trend') and self.trend == "down":
            prices = [self.base_price - i * 0.5 for i in range(self.periods)]
        else:
            prices = [self.base_price] * self.periods
        
        return pd.DataFrame({
            'open': prices,
            'high': [p * 1.01 for p in prices],
            'low': [p * 0.99 for p in prices],
            'close': prices,
            'volume': [1000000] * self.periods
        })
```

### Testing Requirements

- **Performance Benchmarks**: Yes, for critical trading paths
- **Async Tests**: High-level integration tests only
- **Property Testing**: Minimal, only for financial calculations
- **Focus**: Thorough integration tests over isolated unit tests
- **CI/CD**: All tests must pass to deploy (blocking)

### Test Execution

```bash
# Run all tests (blocks deployment)
pytest tests/

# Run integration tests for a feature
pytest tests/integration/signal_processing/

# Run with performance benchmarks
pytest tests/ --benchmark-only

# Run specific critical path tests
pytest tests/ -m critical

# Debug mode - keep test files
DEBUG_TESTS=1 pytest tests/
```

## Self-Healing Patterns

### Retry with Circuit Breaker

```python
from typing import TypeVar, Callable, Optional, Literal
from functools import wraps
import time

T = TypeVar('T')

class CircuitBreaker:
    """Circuit breaker for self-healing operations"""
    
    def __init__(
        self,
        failure_threshold: int = 5,
        recovery_timeout: int = 60,
        expected_exception: type[Exception] = Exception
    ):
        self.failure_threshold = failure_threshold
        self.recovery_timeout = recovery_timeout
        self.expected_exception = expected_exception
        self.failure_count = 0
        self.last_failure_time: Optional[float] = None
        self.state: Literal["closed", "open", "half_open"] = "closed"

def self_healing_operation(
    max_retries: int = 3,
    backoff_factor: float = 2.0,
    circuit_breaker: Optional[CircuitBreaker] = None
) -> Callable:
    """Decorator for self-healing operations with retry logic"""
    
    def decorator(func: Callable[..., T]) -> Callable[..., T]:
        @wraps(func)
        def wrapper(*args, **kwargs) -> T:
            last_exception = None
            
            for attempt in range(max_retries):
                try:
                    # Check circuit breaker
                    if circuit_breaker and circuit_breaker.state == "open":
                        raise CriticalTradingError("Circuit breaker is open")
                    
                    result = func(*args, **kwargs)
                    
                    # Reset circuit breaker on success
                    if circuit_breaker:
                        circuit_breaker.failure_count = 0
                        circuit_breaker.state = "closed"
                    
                    return result
                    
                except Exception as e:
                    last_exception = e
                    
                    # Log attempt failure
                    log_event(
                        "WARNING",
                        "retry_attempt_failed",
                        LogContext.ERROR_RECOVERY,
                        function=func.__name__,
                        attempt=attempt + 1,
                        error=str(e)
                    )
                    
                    # Update circuit breaker
                    if circuit_breaker:
                        circuit_breaker.failure_count += 1
                        if circuit_breaker.failure_count >= circuit_breaker.failure_threshold:
                            circuit_breaker.state = "open"
                            circuit_breaker.last_failure_time = time.time()
                    
                    # Exponential backoff
                    if attempt < max_retries - 1:
                        sleep_time = backoff_factor ** attempt
                        time.sleep(sleep_time)
            
            # All retries exhausted
            mode = ExecutionMode(os.getenv("EXECUTION_MODE", "demo"))
            if mode == ExecutionMode.LIVE:
                raise CriticalTradingError(
                    f"Operation {func.__name__} failed after {max_retries} attempts"
                ) from last_exception
            else:
                log_event(
                    "ERROR",
                    "operation_failed_degrading",
                    LogContext.ERROR_RECOVERY,
                    function=func.__name__,
                    mode=mode.value,
                    error=str(last_exception)
                )
                return get_fallback_result(func.__name__)
        
        return wrapper
    return decorator
```

## Import Standards

```python
# Standard library imports (alphabetical)
import os
import time
from datetime import datetime
from decimal import Decimal
from typing import Dict, List, Optional, Protocol, TypeAlias, Literal

# Third-party imports (alphabetical)
import pandas as pd
from pydantic import BaseSettings, Field

# Local imports (absolute paths from src/)
from core.models.signal import Signal
from core.models.position import Position
from adapters.brokers.protocols import BrokerProtocol
from application.services.signal_processor import SignalProcessor
```

### Import Organization Rules

- **Standard library first**: Built-in Python modules
- **Third-party second**: External packages (pip installed)
- **Local imports last**: Project modules
- **Alphabetical within groups**: For consistency
- **Absolute paths**: Always use absolute imports from `src/`
- **Group separation**: Blank lines between import groups