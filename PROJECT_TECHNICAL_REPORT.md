# High-Frequency Trading Simulator
## Deep Technical Project Report

- Analysis date: 2026-02-18
- Repository path: `/Users/DEVDESAI1/Desktop/Projects/High-Frequency-Trading-Simulator-main`
- Analysis mode: static code/repository analysis (build and test execution unavailable in current environment)

## 1. Executive Summary
This repository is a hybrid **C++ + Python market-microstructure research platform** centered on:

1. A deterministic limit order book and event simulation core in C++.
2. Python orchestration for replay, strategy testing, risk, logging, stress benchmarking, and dashboards.
3. Hawkes-process simulation and calibration workflows (classical and neural-surrogate variants).
4. Weekly research/engineering pipelines (week4–week8) producing metrics and figures under `results/` and `logs/`.

The codebase is feature-rich and research-oriented, but the current `main` snapshot has **material integration drift** (missing source files and API mismatches) that likely prevents a clean C++ build.

## 2. Scope and Methodology
### 2.1 What was analyzed
- CMake/build config, CI workflow, docs, source code, Python packages, scripts, tests, experiment configs/results, and artifact directories.

### 2.2 What was not executed
- C++ configure/build/test (`cmake` missing in environment).
- Python tests (`pytest` missing in environment).

### 2.3 Repository footprint (quick stats)
- Total files discovered: `694`
- Approx code/docs/config lines (selected tree): `46,726`
- Python lines (`src/`, `python/`, `tests/`, `scripts/`, `experiments/`): `17,027`
- C++ `.cpp` lines (`src/`): `5,948`
- Primary code mix in core trees:
  - `95` Python files
  - `28` C++ source files
  - `19` C++ headers
  - `23` JSON configs/results

## 3. Project Purpose and Functional Goals
The project targets practical HFT/microstructure experimentation:

- Simulate clustered order flow with Hawkes processes.
- Route simulated/replayed events through a deterministic LOB model.
- Run strategies (market-making baseline) with risk controls.
- Compute PnL/risk/latency/throughput metrics with reproducible logs.
- Visualize behavior via Matplotlib/Plotly/Streamlit.
- Run comparative ML experiments for neural Hawkes surrogates.

## 4. High-Level Architecture
```mermaid
flowchart LR
    A["Historical/Synthetic Events"] --> B["C++ Order-Flow/Hawkes Core"]
    B --> C["Matching + Execution Cost"]
    C --> D["Python Backtester Orchestration"]
    D --> E["Risk + PnL + Controls"]
    D --> F["Metrics/Logs JSONL/SQLite"]
    F --> G["Reports/Plots/Stress Summaries"]
    B --> H["C APIs (hawkes/orderbook)"]
    H --> I["ctypes Bridges in Python"]
    I --> J["Streamlit & Timeline Dashboards"]
    D --> K["Experiment Scripts + Week Pipelines"]
    K --> L["results/ + logs/ + experiments/summary"]
```

## 5. Core Technology Stack (What / How / Why)
| Layer | What is used | How it is used | Why it is used |
|---|---|---|---|
| Native core | C++20 (CMake project `hft_core`) | Order book, Hawkes simulation, execution-cost engine, runtime threading | Deterministic behavior and higher throughput on hot paths |
| Python app layer | Python 3.10+ modules under `python/` | Backtesting orchestration, risk, replay, stress, plotting, Streamlit | Fast iteration and analysis ergonomics |
| Interop | `ctypes` + shared libs (`hawkes_bridge`, `order_book_bridge`) | Python calls native simulators/order book | Keep heavy compute native while exposing Python API |
| Concurrency | `boost::lockfree::spsc_queue` (C++), `threading` + queue abstractions (Python) | Producer/consumer pipelines | Low-overhead event passing in runtime benchmarks |
| Numerics / stats | NumPy, SciPy, statsmodels | Calibration, diagnostics, optimization, metrics | Standard scientific computing stack |
| ML | PyTorch (`neural_hawkes.py`) | Neural Hawkes surrogate training and benchmarking | Flexible model backbones (GRU/LSTM/Transformer/MLP) |
| Visualization | Matplotlib, Plotly, Streamlit | Static and interactive diagnostics | Research communication and exploratory analysis |
| CI | GitHub Actions (`.github/workflows/ci.yml`) | Python formatting/lint/tests + smoke scripts | Automated regression checks for Python layer |

## 6. C++ System Deep Dive

### 6.1 Order model and LOB internals
Primary files:
- `src/Order.hpp`
- `src/OrderBook.hpp`
- `src/OrderBook.cpp`

#### What
- `Order` contains id, side, price, quantity, timestamp, and execution-cost fields (`execution_price`, `slippage`, impacts).
- `OrderBook` supports add, cancel, match, best bid/ask, and depth snapshots.

#### How
- Price normalization: `price * 10,000` into integer ticks (`kPriceScale = 10'000`).
- Book structure:
  - Per-side `FlatBook` with sorted `vector<Entry>` + `unordered_map<PriceTick, index>`.
  - Per-price FIFO linked list (`OrderNode` head/tail).
- Memory strategy:
  - Custom `OrderPool` block allocator for `OrderNode` reuse.
- Order lookup:
  - Dense id-indexed `LocatorTable` for O(1)-style cancel lookup.

#### Why
- Integer ticks avoid floating-point drift in comparisons.
- Contiguous vectors and pooled nodes improve cache locality and reduce allocation churn.
- Locator table gives predictable cancel performance.

### 6.2 Matching semantics
- Aggressor-side match walks opposite book levels in price priority, then per-level FIFO.
- Partial fills update resting quantity; depleted orders are removed and returned to pool.
- Fill payload includes executed quantity and fill price.

### 6.3 Latency model and queue
Primary file: `src/latency_model.hpp`

#### What
- `ExponentialLatencyModel` produces event delays.
- `LatencyQueue<T>` has two implementations:
  - Default: ring-buffer ingest + heap drain hybrid.
  - Optional legacy: `std::priority_queue` when `HFT_LEGACY_LATENCY_QUEUE` is enabled.

#### How/Why
- Hybrid queue allows cheap append bursts plus efficient ready-time extraction.
- Compile-time switch preserves backward behavior for comparison.

### 6.4 Hawkes process engine
Primary files:
- `src/hawkes_engine.hpp`
- `src/hawkes_core.cpp`
- `src/hawkes.hpp` (separate header-only namespace `hawkes`)

#### What
- Multivariate exponential Hawkes process (`ExponentialHawkesProcess`) implementing thinning.

#### How
- Maintains flattened alpha/beta matrices and excitation state arrays.
- Candidate-state acceptance/rejection loop with intensity upper bound updates.
- Optional mark sampler injection.

#### Why
- Flattened matrices reduce pointer indirection versus nested vectors.
- Explicit state decay/jump logic is faster for repeated sampling loops.

### 6.5 Execution-cost model
Primary files:
- `src/execution_cost.hpp`
- `src/execution_cost.cpp`
- `src/execution_engine.cpp` (duplicate implementation with profiling macro)

#### What
- Implements Almgren–Chriss-style temporary/permanent impact and implementation shortfall aggregation.

#### How
- Aggregates fills -> executed price, slippage, temporary cost (`eta * qty * aggressiveness`), permanent cost (`0.5 * gamma * qty^2`).
- Stores execution ledger and running cumulative totals.

#### Why
- Separates microstructure matching from cost accounting, enabling policy experiments over aggressiveness and impact coefficients.

### 6.6 Adaptive execution extension
Primary files:
- `src/adaptive_engine.hpp`
- `src/adaptive_engine.cpp`

#### What
- `AdaptiveExecutionEngine` adjusts aggressiveness and risk budget using rolling latency/PnL/volatility statistics.

#### How/Why
- Sliding-window mean/variance/drift controls allow dynamic behavior under changing latency and volatility regimes.

### 6.7 Single-thread simulator orchestration
Primary files:
- `src/simulator_core.hpp`
- `src/simulator_core.cpp`
- `src/main.cpp`

#### Flow
1. Build Hawkes process with config.
2. Seed order book around midprice.
3. Sample event -> latency queue -> flush ready arrivals.
4. Aggressive execution against book + liquidity reseed.
5. Record execution costs and summary metrics.
6. Write arrival/intensity CSVs.

### 6.8 Multi-thread runtime orchestration
Primary files:
- `src/event_engine.hpp/.cpp`
- `src/matching_engine.hpp/.cpp`
- `src/engine_runtime.hpp/.cpp`

#### Flow
- `EventEngine` produces Hawkes events onto SPSC queue.
- `MatchingEngine` consumes events, applies latency, matches into LOB, records execution.
- `AnalyticsLogger` intended to consume match outputs (currently unresolved due missing logger implementation).
- `EngineRuntime` gathers thread stats and resource samples (CPU/RSS snapshots).

### 6.9 Profiling utilities
Primary files:
- `src/perf/Profiler.hpp`
- `src/perf/Profiler.cpp`
- `src/perf/ScopedTimer.hpp`

#### What/How
- Compile-time macro-gated profiling scopes (`HFT_ENABLE_PROFILING`).
- Aggregates per-path timing stats and writes report + folded stacks.

#### Why
- Supports flamegraph generation and hotspot attribution with low intrusion.

## 7. Native C API and Python Bridges

### 7.1 Order book bridge
Primary files:
- `src/order_book_c_api.cpp`
- `python/backtester/_order_book_bridge.py`

#### What
- C ABI wrappers for create/destroy/add/cancel/best bid/ask/execute/snapshot.

#### How
- Python ctypes wrapper resolves shared library from build directories or env var.
- Converts C structs into Python dictionaries/lists.

#### Important behavior
- Python `CppOrderBook` currently supports **LIMIT** orders only; non-limit order types raise `NotImplementedError`.

### 7.2 Hawkes bridge
Primary files:
- `src/hawkes_c_api.cpp`
- `python/simulate.py`
- `python/bridge_utils.py`

#### What
- C ABI for exponential/power-law/poisson simulation.

#### How
- Python attempts native call first; falls back to pure-Python implementation if bridge missing.
- Optional Python mark sampler passed to native via callback.

#### Why
- Keeps same Python API regardless of native availability and preserves portability.

## 8. Python Backtester Architecture Deep Dive
Primary files:
- `python/backtester/backtester.py`
- `python/backtester/order_book.py`
- `python/backtester/risk.py`
- `python/backtester/logging.py`
- `python/backtester/replay.py`
- `python/backtester/concurrent.py`
- `python/backtester/risk_controls.py`

### 8.1 Core orchestrator (`Backtester`)
#### What
- Event-driven loop coordinating book updates, fills, strategy callbacks, risk, and logging.

#### How
- Deterministic digest updated from ordered ORDER/CANCEL/FILL/SNAPSHOT payloads.
- Timer scheduler (`schedule_timer`, heap) for strategy timers.
- Latency buckets for decision/submit timing.

#### Why
- Deterministic replay and regression validation.

### 8.2 Order book adapters
#### PythonOrderBook
- Supports `LIMIT`, `ICEBERG`, `STOP`, `PEGGED` semantics, stop triggers, pegged repricing, iceberg replenishment.

#### CppOrderBook
- Fast native backend via ctypes bridge.
- Feature scope currently narrower (LIMIT-only on enqueue path).

### 8.3 Risk and controls
#### RiskEngine
- Tracks lots, inventory, realized/unrealized PnL, exposure, warnings/halts.

#### SlidingWindowRateLimiter
- Enforces order/cancel action frequency limits.

### 8.4 Metrics logging
- JSONL and optional SQLite sink.
- Run summary includes OTR/fill efficiency/latency percentiles/timing buckets/digest.

### 8.5 Replay and concurrency
- `ReplayEngine`: real-time or accelerated event playback.
- `ConcurrentBacktester`: ingest/strategy/order loops with lock-guarded state transitions.
- `RingBufferQueue`: fixed-capacity queue option to reduce allocation overhead.

## 9. Strategy Layer
Primary file: `python/strategies/market_maker.py`

- Reference market-making strategy with configurable spread, quote size, skew, update interval.
- Supports emitting LIMIT/ICEBERG/STOP/PEGGED order requests.
- Cancels and refreshes working quotes periodically.

Why: provides deterministic baseline policy for replay/performance experiments.

## 10. Analytics, Visualization, and UI

### 10.1 Core analytics modules
- `python/kernels.py`: kernel math primitives.
- `python/viz.py`: intensity and ACF plotting helpers.
- `python/timeline_dashboard.py`: combined timeline/intensity/bin-count visualizations.
- `python/demo.py`: reproducible demo artifact generation.

### 10.2 Streamlit apps
- `python/streamlit_app.py`: Hawkes parameter exploration and overlays.
- `python/streamlit_app_backtest.py`: backtest replay diagnostics from uploaded CSV.

Why: turns simulation and replay outputs into interactive, communication-friendly artifacts.

## 11. Neural Hawkes Research Pipeline
Primary file: `neural_hawkes.py`

### What
- Single-file training/evaluation pipeline for sequence modeling of event type + inter-arrival predictions.

### How
- Dataset/windowing: `EventSequenceDataset` + collate/padding/masks.
- Backbones: GRU/LSTM/MLP/Transformer.
- Objective: CE(type) + weighted MSE(next delta).
- Outputs: train/val/test metrics, rescaling diagnostics, runtime stats, artifact folder support.

### Why
- Comparative baseline for ML-driven Hawkes-like modeling in the same repo.

## 12. Experiment and Weekly Automation Pipelines

### 12.1 Matrix experiments
- `experiments/run_matrix.py`: runs JSON-defined experiment sets via `run_experiment`.
- `experiments/aggregate_results.py` and `scripts/collect_runs.py`: summarize run metrics.

### 12.2 Data prep scripts
- `scripts/preprocess_binance.py`: clean raw Binance trades + bars.
- `scripts/preprocess_lobster.py`: convert LOBSTER messages to NPZ sequences.
- `scripts/pack_binance_npz.py`: merge per-day arrays into NPZ + metadata.

### 12.3 Stress/perf/risk suites
- `python/scripts/run_benchmarks.py`
- `python/scripts/benchmark_architectures.py`
- `python/scripts/run_stress_suite.py`
- `python/scripts/aggregate_stress_metrics.py`
- `python/scripts/run_risk_controls.py`

### 12.4 Week5–Week8 pipelines
- Week5 empirical/robustness Hawkes calibration scripts produce calibration diagnostics and summaries.
- Week6 execution cost and impact scripts generate calibration and sensitivity outputs.
- Week7 adaptive simulation/strategy calibration/PnL analytics scripts generate synthetic regime diagnostics.
- Week8 scripts include synthetic optimization/realtime/fault-validation outputs and C++ integration demo.

## 13. Data and Artifact Lifecycle
- Raw/processed/replay datasets under `data/`.
- Runtime and benchmark logs under `logs/`.
- Weekly outputs under `results/week*`.
- Experiment result bundles under `experiments/runs` and `experiments/summary`.
- `python.analysis.ArtifactWriter` standardizes metadata sidecars for reproducibility.

## 14. Testing and CI Coverage

### 14.1 Python test coverage areas
- Deterministic digest/replay behavior.
- Risk/PnL logic and risk-limit halts.
- Order-type behavior (iceberg/stop/pegged in PythonOrderBook).
- Concurrency invariance (serial vs concurrent).
- Stress suite outputs and sequence validation.
- Neural Hawkes dataset/model smoke paths.

### 14.2 C++ test coverage areas
- LOB best bid/ask, FIFO, cancel behavior (`tests/order_tests.cpp`).
- Execution-cost model tests (`tests/execution_cost_test.cpp`).
- Hawkes MLE gradient/parameter recovery (`tests/hawkes_mle_test.cpp`).

### 14.3 CI behavior
- Current GitHub Actions workflow validates **Python layer only** (black/flake8/pytest + smoke scripts).
- No active C++ compile/test stage in CI workflow.

## 15. Critical Findings (Current Technical Risks)

### 15.1 Build-breaking missing files referenced by CMake
Missing but referenced in `CMakeLists.txt`:
- `src/logger.cpp`
- `src/thread_utils.cpp`
- `src/perf/ParallelBenchmark.cpp`
- `src/execution_cost_runner.cpp`

Missing headers included by runtime code:
- `src/logger.hpp`
- `src/thread_utils.hpp`

### 15.2 API mismatches in active code paths
- `OrderBook` exposes `match(...)`, but `matching_engine.cpp` / `simulator_core.cpp` call `match_into(...)`.
- `ExecutionEngine` header exposes constructor with only `ExecutionCostConfig`, but callers pass `(config, max_events)` and call `.reserve(...)`.

### 15.3 Duplicate/divergent implementations
- Hawkes engine duplicated:
  - `src/hawkes_core.cpp` (aligned with current header)
  - `src/hawkes_engine.cpp` (stale, references non-existent members)
- Execution engine duplicated:
  - `src/execution_cost.cpp`
  - `src/execution_engine.cpp`

### 15.4 Test entry inconsistency
- `tests/test_main.cpp` uses `minimal_catch::run_all()` while CMake test targets use `Catch2::Catch2WithMain`.

### 15.5 Documentation drift
- README/docs present claims (e.g., broad C++ support for advanced order types, tests passing, 100% coverage) that are not guaranteed by current source/build state.
- README mentions C++17 while CMake enforces C++20.

### 15.6 Platform artifact mismatch
- Bundled `python/lib/linux/libhawkes_bridge.so` is Linux ELF; not directly usable on macOS.

## 16. Architectural Strengths
- Clear separation between native performance-critical logic and Python orchestration.
- Strong reproducibility orientation (seeds, digesting, metadata sidecars, deterministic suites).
- Rich research tooling around Hawkes diagnostics and benchmark automation.
- Good test breadth on Python behavior and strategy/risk edge cases.

## 17. Architectural Weaknesses / Debt
- Integration drift between evolving modules and CMake target graph.
- Multiple overlapping implementations (execution/hawkes) increase maintenance risk.
- CI does not protect C++ build health.
- Some subpackages (`src/hawkes/*`) remain scaffold-only (`NotImplementedError`), increasing ambiguity.

## 18. Prioritized Remediation Plan

### Priority 0 (restore build coherence)
1. Resolve missing runtime files (`logger`, `thread_utils`, missing benchmark runners) or remove references from CMake.
2. Unify OrderBook matching API (`match` vs `match_into`).
3. Unify ExecutionEngine API and all call sites (`reserve`/constructor signature).
4. Remove or archive stale duplicate source files not part of canonical path.

### Priority 1 (protect correctness)
1. Add C++ compile and test stages to CI.
2. Add integration tests for bridge loading and CppOrderBook parity against PythonOrderBook where applicable.
3. Clarify canonical Hawkes implementation path (core vs header-only vs scaffold package).

### Priority 2 (documentation and developer experience)
1. Update README/docs to match actual capabilities and build requirements.
2. Add one authoritative architecture doc mapping production-ready vs experimental modules.
3. Explicitly mark generated/static result artifacts vs source-of-truth scripts.

## 19. Build/Run Status in Current Environment
- `cmake --version`: command not found
- `pytest --version`: command not found
- `python3 -m pytest --version`: module not installed

Result: this report is static-analysis based; runtime behavior claims are inferred from code and existing artifacts, not freshly executed in this environment.

## 20. Conclusion
This project is a substantial research and engineering sandbox with a strong conceptual architecture: deterministic native simulation core + Python experimentation ecosystem + reproducibility-oriented tooling. The main blocker is not design intent but **integration consistency**. Once source/API/CMake drift is resolved and C++ checks are reinstated in CI, the repository can function as a robust end-to-end microstructure simulation and benchmarking platform.
