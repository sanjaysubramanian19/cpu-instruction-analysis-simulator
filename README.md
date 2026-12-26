# Integrated CPU Instruction Analysis, Pipeline Performance & Intelligent Search Simulator

A browser-based simulator that connects instruction validation, five-stage CPU pipeline visualization, and shortest-path search. Explore how an assembly-like instruction sequence is checked, how dependencies affect pipeline timing, and how A* and Dijkstra search a shared state-space graph.

**Demo:** [Open the simulator](https://cpu-instruction-analysis-simulator.vercel.app) · **Source:** [GitHub repository](https://github.com/sanjaysubramanian19/cpu-instruction-analysis-simulator)

The demo URL returned HTTP 200 on 26 December 2026. Interactive behavior was not independently verified.

## Overview

CPU pipelines and graph-search algorithms are easier to inspect when intermediate states are visible. This project brings them together in an interactive interface that exposes automaton transitions, pipeline cycles, and search decisions.

The application runs in the browser using React and JavaScript. It includes individual labs and an integrated workflow for exploring the engines together.

## Features

- **Instruction validation** — Check assembly-like input against a grammar using a regular-expression parser and Thompson-style ε-NFA construction.
- **Automaton visualization** — View SVG state diagrams and trace input through ε-closures.
- **Pipeline simulation** — Inspect instruction overlap across IF, ID, EX, MEM, and WB, including modeled data hazards, structural stalls, and branch flushes.
- **Performance metrics** — Compare pipelined and sequential cycle counts and inspect speedup, throughput, utilization, and CPI.
- **Graph search** — Explore A* and Dijkstra with a custom binary min-heap, search histories, and edge-relaxation logs.
- **Search comparison** — Compare path costs and expansion counts on a shared graph.
- **Integrated workflow** — Follow validation, pipeline simulation, graph construction, and search results in sequence.
- **Test laboratory** — Run the described unit and integration checks from the interface.

Supported opcodes are `LOAD`, `STORE`, `ADD`, `SUB`, `MUL`, and `BEQ`. The parser checks opcode and minimum operand count. It does not fully validate register names or immediate values.

## Architecture

```text
Assembly-like input
        |
        v
Instruction validation / ε-NFA
        |
        v
Five-stage pipeline simulator
        |
        v
Execution state-space graph
        |
        +-------------------+
        |                   |
        v                   v
      A* search          Dijkstra
        |                   |
        +---------+---------+
                  |
                  v
       Comparison and visualization
```

The design separates simulation logic in `src/engine/` from React views in `src/components/`. Both search algorithms receive the same graph so their results can be compared. The integrated workflow builds a simplified graph from the parsed instruction list. Each instruction gets EX and WB nodes with fixed edge weights. The graph does not encode the full cycle matrix or all possible CPU schedules. A separate preset graph is also available.

## Tech stack

| Technology | Role |
| --- | --- |
| React | Interactive components and state management |
| JavaScript (ES modules / modern syntax) | Simulation and search logic |
| Vite | Development server and production build |
| CSS | Layout and styling |
| SVG | Automaton and graph diagrams |
| lucide-react | Interface icons |

The package manifest specifies React 18 and Vite 5. The engines use custom JavaScript implementations of the described algorithms.

## Algorithms

### Thompson's construction

The parser handles symbols, grouping, alternation, concatenation, and Kleene star. Thompson's construction combines fragments with ε-transitions to form an ε-NFA. The simulator follows ε-closures and symbol transitions to determine acceptance.

### Five-stage pipeline

The simulator models instruction fetch (IF), decode (ID), execute (EX), memory access (MEM), and write-back (WB). Dependencies can introduce stalls, while modeled branch handling can flush in-flight work.

For an ideal single-issue pipeline with `n ≥ 1` instructions and `k` equal-duration stages, the simplified cycle count is `k + n - 1`. With `s` additional stall or flush cycles, it becomes `k + n - 1 + s`. Under the same assumptions, sequential execution takes `n × k` cycles. Speedup is sequential cycles divided by pipelined cycles. Actual results depend on the simulator's timing and hazard rules.

### A* and Dijkstra

A* prioritizes `f(n) = g(n) + h(n)`, where `g` is the accumulated path cost and `h` estimates the remaining cost. The implementation uses a scaled Euclidean heuristic. Its admissibility depends on how coordinates and edge costs are defined.

Dijkstra settles vertices in increasing distance order and relaxes outgoing edges using `dist[v] = min(dist[v], dist[u] + w(u,v))`. It requires non-negative edge weights.

The binary min-heap supports priority-queue operations including insertion, extraction, and priority updates. Search histories make it possible to compare expansions and inspect path reconstruction. Equal optimal costs are expected when A* uses an appropriate heuristic and both algorithms solve the same reachable problem.

## Project structure

Key files in the repository are shown below.

```text
.
├── package.json
├── vite.config.js
├── index.html
├── README.md
├── DEMO_SCRIPT.md
├── src/
│   ├── main.jsx
│   ├── App.jsx
│   ├── App.css
│   ├── index.css
│   ├── engine/
│   │   ├── regexParser.js
│   │   ├── regexToAutomaton.js
│   │   ├── automatonSimulator.js
│   │   ├── instructionValidator.js
│   │   ├── pipelineSimulator.js
│   │   ├── pipelineMetrics.js
│   │   ├── priorityQueue.js
│   │   ├── graph.js
│   │   ├── astar.js
│   │   ├── dijkstra.js
│   │   ├── integratedWorkflow.js
│   │   └── testSuite.js
│   ├── components/
│   │   ├── IntegratedAnalysis.jsx
│   │   ├── FlatLab.jsx
│   │   ├── AutomatonVisualizer.jsx
│   │   ├── PipelineLab.jsx
│   │   ├── PipelineMatrix.jsx
│   │   ├── AStarLab.jsx
│   │   ├── DijkstraLab.jsx
│   │   ├── GraphVisualizer.jsx
│   │   ├── Comparison.jsx
│   │   └── TestLaboratory.jsx
│   └── utils/
└── ...
```

## Getting started

### Prerequisites

- Node.js and npm. The test suite was run with Node.js 24.22.3. The package manifest does not pin a Node.js version.

### Install and run

Clone the repository and enter its directory.

```bash
git clone https://github.com/sanjaysubramanian19/cpu-instruction-analysis-simulator.git
cd cpu-instruction-analysis-simulator
```

```bash
npm install
npm run dev
```

Open the local URL printed by Vite. The repository configures port 3000 by default.

To create and preview a production build

```bash
npm run build
npm run preview
```

The repository includes a lockfile. Use `npm ci` instead of `npm install` for a clean install.

## Try the simulator

1. Open the integrated analysis view and enter a supported instruction sequence or choose a preset.
2. Inspect validation results and the automaton trace.
3. Step through the pipeline matrix and inspect modeled stalls or flushes.
4. Review performance metrics and the generated graph.
5. Compare A* and Dijkstra path costs and expansion counts.

Example input

```text
ADD R1, R2, R3
SUB R4, R1, R5
MUL R6, R4, R7
```

## Screenshots and demo

- **Live demo** — [Open the simulator](https://cpu-instruction-analysis-simulator.vercel.app). The URL returned HTTP 200 on 26 December 2026.
- **Dashboard** — Add a screenshot of the main view.
- **Pipeline matrix** — Add a screenshot showing an instruction dependency and its modeled stall.
- **Search comparison** — Add a screenshot of the graph and search metrics.

Once screenshots are committed, replace these notes with relative image links, for example `![Pipeline matrix](docs/images/pipeline.png)`.

## Testing

The browser includes a test laboratory. The exported JavaScript runner can also be run from the repository root.

A local run with Node.js 24.22.3 on 26 December 2026 returned

| Suite | Passed | Failed |
| --- | ---: | ---: |
| Unit checks | 36 | 0 |
| Unit and integration checks | 44 | 0 |

The full suite includes eight integration checks. Results apply to the downloaded main-branch source and should be rechecked after changes.

```bash
node --input-type=module -e "import { runAllTests } from './src/engine/testSuite.js'; const r = runAllTests(true); console.log(r.summary); if (r.summary.failed) process.exitCode = 1;"
```

Pass `false` to `runAllTests` to report only unit checks. The runner currently executes integration checks even when they are excluded from the returned summary.

The checks cover automaton acceptance and syntax errors, pipeline timing and hazards, shortest paths, heuristic properties, and integrated workflow boundaries.

## Limitations

- The pipeline is a single-issue, in-order educational model. Its timing should not be treated as a measurement of a physical CPU.
- Cache hierarchies and out-of-order execution are outside the described model.
- The automaton engine targets ε-NFAs. DFA minimization is not included.
- Dijkstra requires non-negative edge weights. A* optimality depends on the heuristic and search implementation.
- The search component uses heuristic search and does not train a machine-learning model.
- Search expansion counts depend on graph structure, heuristic quality, and tie-breaking. No general performance improvement is claimed.

## Future improvements

- Add reproducible benchmarks with documented graph inputs and timing methodology.
- Expand tests for invalid instructions, hazard interactions, unreachable goals, and heuristic assumptions.
- Add DFA conversion or minimization as an optional visualization.
- Explore configurable branch prediction, forwarding, or multi-issue pipeline models.
- Evaluate bidirectional search and weighted A* with explicit cost and optimality trade-offs.
- Add screenshots and a short walkthrough of the hosted demo.

