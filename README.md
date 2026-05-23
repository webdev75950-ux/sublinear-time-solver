# 12. Sublinear-Time Solver - O(log n) Linear Systems

## Classification
- **Category:** Rare Algorithm / Numerical Linear Algebra
- **Author:** ruvnet
- **Language:** Rust (compiled to WASM)
- **Source:** GitHub (`ruvnet/sublinear-time-solver`), npm
- **License:** MIT
- **Stars:** 76 | **Forks:** 31

## Overview

A **true O(log n)** sublinear-time solver for asymmetric diagonally dominant systems. Exposes Neumann series, push, and hybrid random-walk algorithms with npm/npx CLI and Flow-Nexus HTTP streaming.

### Supported Methods

| Method | Complexity | Description | Best For |
|--------|-----------|-------------|----------|
| `solveTrueSublinear` | **O(log n)** | Johnson-Lindenstrauss + adaptive Neumann | TRUE sublinear for diagonally dominant |
| `neumann` | O(k * nnz) | Neumann series expansion | Diagonally dominant with k terms |
| `forward-push` | O(1/epsilon) | Forward residual propagation | Sparse with local structure |
| `backward-push` | O(1/epsilon) | Backward residual propagation | Known target nodes |
| `random-walk` | O(sqrt(n)/epsilon) | Hybrid Monte Carlo | Massive sparse graphs |
| `auto` | O(log n) -> O(sqrt(n)) | Intelligent hierarchy | Automatic optimization |

### Key Features

- **TRUE O(log n)** via Johnson-Lindenstrauss dimension reduction
- WASM-accelerated operations for near-native performance
- PageRank computation using optimal sublinear method selection
- Intelligent auto-selection based on matrix properties
- MCP tools for integration with LLM agents

## Architecture

```
Request -> TRUE O(log n) -> WASM O(sqrt(n)) -> Traditional fallbacks
          (if matrix fits)   (if moderate)     (general purpose)
```

## Use Cases

- Network flow optimization
- Large sparse graph analysis
- PageRank computation
- Edge computing algorithms
- Scientific computing applications

## Where to Find

- **GitHub**: https://github.com/ruvnet/sublinear-time-solver
- **npm**: `npx sublinear-time-solver` (WASM CLI)
- **Releases**: v1.7.2 (latest, May 2026)
- **Languages**: Rust (38.4%), JavaScript (36.3%), TypeScript (22.0%), Python (2.1%)

## Significance

This is one of the first practical implementations of truly **sublinear algorithms** for linear systems -- a largely theoretical area until now. The intelligent method selection automatically chooses the optimal algorithm based on matrix properties and convergence analysis.
