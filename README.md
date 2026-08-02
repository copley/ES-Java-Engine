# ES-Java-Engine

Requirements: Java 25 Event-Driven MES Research Engine

1. Project objective

Build a production-style Java 25 application that:

Receives MES market data from Interactive Brokers.

Reconstructs Level 1 and Level 2 market state.

Generates testable long-only scalping signals.

Applies mandatory risk controls before creating orders.

Supports deterministic historical replay.

Executes only against an IBKR paper account initially.

Records sufficient evidence to determine whether the strategy has a genuine net advantage.

Demonstrates employable Java, testing, database, DevOps and system-design skills.


The system must not claim or assume profitability.

2. Initial scope

instrument: MES
exchange: CME
direction: LONG_ONLY
maximum_position: 1_contract
environment: IBKR_PAPER
initial_port: 7497
live_trading: prohibited
java_version: 25
build_tool: Gradle
database: PostgreSQL
deployment: Docker

Excluded from version 1:

Real-money execution

Short selling

Multiple instruments

Machine-learning models

Web or mobile trading controls

Unattended strategy optimisation

High-frequency or colocated trading

Automated promotion from paper to live


3. Functional requirements

FR-001: IBKR connection

The system shall:

Connect to TWS or IB Gateway through the official Java API.

Permit only configured paper-trading ports.

Reject known live-trading ports.

Use a unique IBKR client ID.

Detect connection loss and restoration.

Restore subscriptions following reconnection.

Reconcile positions, executions and open orders after reconnecting.

expose connection health and last-message time.


FR-002: Contract resolution

The system shall:

Resolve the active MES futures contract from an explicit configuration.

Validate symbol, expiry, exchange, currency and multiplier.

Reject ambiguous or expired contracts.

Record the IBKR contract identifier.

Require manual approval before changing contract month.


Automatic futures rollover is excluded from version 1.

FR-003: Market-data ingestion

The engine shall receive:

Bid and ask prices

Bid and ask sizes

Last trade price and size

Tick-by-tick trades where subscribed

Level 2 depth updates

Trading status and relevant IBKR errors


Each event shall contain:

event_id:
instrument:
ibkr_request_id:
event_type:
exchange_timestamp:
received_timestamp:
monotonic_sequence:
price_ticks:
size:
source:
connection_generation:

Prices shall be represented in integer ticks or exact decimal values, never compared using raw binary floating point.

FR-004: Order-book reconstruction

The engine shall:

Maintain ordered bid and ask ladders.

Apply insert, update and remove operations.

Maintain a configurable number of depth levels.

Detect crossed, locked, empty or invalid books.

Detect inconsistent depth positions.

suspend signal generation until a valid snapshot is restored.

Produce immutable book snapshots for downstream processing.


FR-005: Feature calculation

The engine shall calculate configurable features including:

Bid/ask spread

Mid-price

Microprice

Top-level imbalance

Multi-level order-book imbalance

Bid and ask replenishment

Trade-flow imbalance

Consecutive aggressive buying or selling

Short-term realised volatility

Price velocity

Pullback distance

Distance from session VWAP

Data age

Estimated entry slippage


Feature calculations must use only information available at that moment. Future information must never leak into a signal.

FR-006: Strategy engine

The initial strategy shall be:

instrument: MES
direction: LONG_ONLY
position_limit: 1
style: pullback_and_order_flow_confirmation

A long signal may be produced only when:

The configured trend condition is positive.

Price has completed a qualifying pullback.

Spread is within the permitted limit.

Market data is current and internally valid.

Selling pressure fails to produce a new qualifying low.

Bid support or replenishment exceeds its threshold.

Price produces a configured confirmation event.

Expected movement exceeds estimated trading costs.

No risk restriction prevents entry.


Every decision cycle shall produce one of:

ENTER_LONG
HOLD
EXIT
ABSTAIN

Every decision shall contain its feature values and reason codes.

FR-007: Risk gateway

No strategy component may communicate directly with the IBKR order API.

The independent risk gateway shall enforce:

Paper-account verification

Long-only trading

MES-only trading

Maximum one contract

Maximum one open entry order

Maximum daily realised loss

Maximum daily combined realised and unrealised loss

Maximum trades per session

Maximum orders and modifications per minute

Maximum consecutive losing trades

Maximum position duration

Maximum permitted spread

Maximum data age

Session trading window

Entry cooldown

Duplicate-order prevention

Connection-health requirements


A rejected order intent shall be recorded with explicit reason codes.

FR-008: Kill switch

The system shall provide a kill switch that:

1. Prevents new orders.


2. Cancels outstanding orders.


3. Optionally flattens the paper position.


4. Records who or what activated it.


5. Requires explicit manual reset.



The kill switch shall activate automatically on:

Risk-limit breach

Unknown position

Persistent stale data

Order-state inconsistency

Repeated connection failure

Unhandled critical exception

Internal event-queue overflow


FR-009: Order management

The order manager shall:

Allocate valid order IDs safely.

Support limit and marketable-limit entry orders.

Support protective stop and profit-taking orders.

Track submitted, acknowledged, partially filled, filled, cancelled and rejected states.

Process duplicate callbacks idempotently.

Monitor both order-status and execution callbacks.

Link exits to the actual filled quantity.

Prevent an exit order from unintentionally opening a short position.

Reconcile internal and broker state.


FR-010: Deterministic event recording

The system shall record:

Raw market events

Normalised events

Book changes

Calculated features

Signals

Risk decisions

Order intents

Broker orders

Broker callbacks

Executions

Position changes

Errors and connection events

Configuration and software version


The critical execution path shall use a local append-only event log. Database persistence may occur asynchronously.

FR-011: Deterministic replay

Given the same:

Recorded events

Strategy configuration

Risk configuration

Application version

Random seed, if applicable


the replay engine shall produce identical:

Feature values

Signals

Risk decisions

Simulated orders

Simulated fills


Replay must support:

Original event speed

Accelerated speed

Maximum processing speed

Single-event stepping

Pausing

Starting from a selected time


FR-012: Fill simulation

Replay shall model:

Bid/ask spread

Configurable latency

Queue assumptions

Partial fills

Slippage

Commissions and exchange fees

Order cancellation delay

Marketable versus passive limits


Results shall be presented under multiple fill assumptions:

OPTIMISTIC
BASE
CONSERVATIVE

FR-013: Paper trading

The application shall default to:

trading_enabled: false
environment: PAPER

Order transmission shall require:

Paper account detected

Explicit runtime trading flag

Valid risk configuration

Successful startup reconciliation

Healthy current market data

No active kill switch


The program shall terminate or refuse orders if a live account is detected.

4. Metrics requirements

The application shall calculate:

Strategy metrics

Trade count

Win rate

Average winner

Average loser

Net expectancy per trade

Profit factor

Total net profit after costs

Maximum drawdown

Consecutive wins and losses

Sharpe-like return measure

MAE and MFE

Average holding time


Execution metrics

Signal-to-submission latency

Submission-to-acknowledgement latency

Submission-to-fill latency

Fill rate

Partial-fill rate

Cancellation rate

Rejection rate

Slippage in ticks

Price movement after fill

Order Efficiency Ratio indicators


System metrics

Market events per second

Queue depth

Dropped-event count

Stale-data incidents

Reconnection count

Processing latency percentiles

JVM heap usage

Garbage-collection pauses

Database-write latency

Replay throughput


Results shall be segmented by:

Time of day

Volatility regime

Spread

Day of week

Entry reason

Exit reason

Strategy version


5. Testing requirements

Unit tests

Required coverage:

Price and tick conversion

Book-update operations

Feature calculations

Signal rules

Every risk rule

Position accounting

Order-state transitions

Fees and slippage

Metrics calculations


Property-based tests

The system shall verify invariants such as:

Bids remain ordered highest to lowest.

Asks remain ordered lowest to highest.

Position never exceeds one contract.

Long-only mode never produces a negative position.

Duplicate callbacks do not duplicate fills.

An invalid market state cannot produce an entry.


Integration tests

Integration tests shall cover:

PostgreSQL persistence

Event-log recovery

IBKR message simulation

Disconnection and reconnection

Partial fills

Rejected orders

Application restart with an existing position

Kill-switch operation


Determinism test

CI shall replay a fixed reference dataset twice and compare output hashes. Different hashes shall fail the build.

Performance tests

The engine must process at least ten times the observed peak MES event rate during replay without losing events.

Latency targets should be measured and documented rather than marketed as exchange-grade latency.

6. Evidence requirements

Before considering any live-trading investigation, the project shall produce:

At least 30 separate paper-trading sessions

At least 500 recorded paper or conservative simulated trades

Positive expectancy after estimated costs

Acceptable maximum drawdown defined in advance

Results across different volatility conditions

Walk-forward rather than in-sample-only results

Parameter-sensitivity analysis

Comparison of replay and paper fills

Zero unresolved critical risk failures

A written explanation of losing periods


Meeting these conditions does not automatically authorise live trading.

7. Technical requirements

language: Java 25
build: Gradle
testing:
  - JUnit 5
  - AssertJ
  - Mockito
  - Testcontainers
database:
  - PostgreSQL
observability:
  - Micrometer
  - Prometheus
  - Grafana
logging:
  - SLF4J
  - Logback
packaging:
  - Docker
ci:
  - GitHub Actions
profiling:
  - Java Flight Recorder
benchmarking:
  - JMH

The domain and replay engines should avoid depending on Spring. Spring Boot may be used around configuration, persistence, health endpoints and reporting.

8. Proposed modules

mes-research-engine/
├── market-domain
├── ibkr-adapter
├── market-recorder
├── order-book
├── feature-engine
├── strategy-engine
├── risk-engine
├── order-manager
├── replay-engine
├── execution-simulator
├── persistence
├── metrics
├── application
└── integration-tests

Dependency direction:

IBKR adapter → domain events → features → strategy → risk → orders
                     ↓
                  recorder
                     ↓
                   replay

The strategy shall never bypass the risk engine.

9. Security and operational requirements

Secrets must not be committed to Git.

Configuration must be validated at startup.

Logs must redact account numbers.

Trading must be disabled by default.

Production startup must fail on unknown configuration.

Every run must record its Git commit and configuration hash.

Docker containers shall run as non-root.

Dependencies shall receive automated vulnerability scanning.

The application shall expose readiness and liveness endpoints.

A supervised process shall restart data collection, but not automatically resume order transmission after a critical failure.


10. Delivery milestones

1. Market recorder: connect, validate MES and record L1/L2 events.


2. Replay engine: reproduce the event stream deterministically.


3. Book and features: reconstruct depth and calculate verified features.


4. Strategy: generate explainable shadow-mode decisions.


5. Risk gateway: enforce and test all hard limits.


6. Simulator: model costs, latency and conservative fills.


7. Paper execution: submit one-contract MES paper orders.


8. Evidence dashboard: report strategy, execution and reliability metrics.


9. Portfolio release: architecture documentation, CI, Docker demonstration and anonymised sample dataset.



The version-one definition of done is a reproducible paper-trading research platform with credible evidence—not a declaration that the algorithm is profitable.