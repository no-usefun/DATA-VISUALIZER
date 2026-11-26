# Data Structures & Algorithms Visualizer

An interactive full-stack visualizer for understanding how classic algorithms execute. Explore sorting, searching, and binary-tree operations through animated, step-by-step execution, synchronized code highlighting, and execution metrics.

**Live demo:** [Open the visualizer](https://data-visualizer-kappa.vercel.app/)  
**Source:** [GitHub repository](https://github.com/no-usefun/DATA-VISUALIZER)

## What it does

The application turns algorithm execution into an interactive experience. Select an algorithm, configure the input, and inspect each execution step instead of treating the algorithm as a black box.

### Supported algorithm categories

- **Sorting:** Bubble Sort, Selection Sort, Insertion Sort, Merge Sort, Quick Sort, and Heap Sort.
- **Searching:** Linear Search and Binary Search.
- **Trees:** breadth-first and depth-first traversal, preorder/inorder/postorder traversal, level-order traversal, tree views, vertical-order traversal, and heap visualizations.

The exact options available in the interface are maintained in the frontend algorithm catalogue and backend algorithm engines.

### Interactive learning features

- Step forward and backward through an execution.
- Play, pause, reset, and adjust visualization speed.
- Generate and configure arrays or tree inputs.
- Inspect comparisons, swaps, progress, and algorithm-specific state.
- View code with the currently executing line highlighted.
- Edit supported input values before execution.
- Return to the dashboard and revisit recent algorithm activity.

## Architecture

The repository is split into a React frontend and a Spring Boot execution API.

```text
Browser
  |
  v
React + TypeScript + Tailwind CSS
  |  algorithm selection, controls, visualization
  |  POST /api/execute
  v
Spring Boot REST API (Java 21)
  |
  v
AlgorithmEngine implementations
  |-- Sorting engines
  |-- Searching engines
  |-- Tree traversal / view / heap engines
  |
  v
Structured execution steps returned as JSON
```

The backend selects an algorithm engine by name and returns a list of structured steps. The frontend consumes those steps to update the visualization and synchronize the code panel.

## Technology stack

| Layer | Technologies |
| --- | --- |
| Frontend | React 19, TypeScript, Vite |
| Styling | Tailwind CSS |
| Code display | react-syntax-highlighter |
| Backend | Java 21, Spring Boot 4 |
| API | Spring MVC / REST |
| Build | Maven, npm |

## API

### Execute an algorithm

`POST /api/execute`

The backend accepts an execution request containing an algorithm identifier and input data, then returns an API response containing the generated steps.

The request/response models are defined in `Backend/src/main/java/com/project/FullStackVisualizer/model`. Refer to those classes for the exact payload schema supported by the current backend.

## Run locally

### Prerequisites

- Java 21
- Node.js and npm
- Maven (or use the included Maven Wrapper)

### 1. Clone the repository

```bash
git clone https://github.com/no-usefun/DATA-VISUALIZER.git
cd DATA-VISUALIZER
```

### 2. Start the backend

Open a terminal:

```bash
cd Backend
./mvnw spring-boot:run
```

On Windows PowerShell:

```powershell
cd Backend
.\mvnw.cmd spring-boot:run
```

### 3. Start the frontend

Open a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Vite prints the local development URL after startup. Keep the backend and frontend running while using the application.

### Production build

```bash
cd frontend
npm run build
```

## Repository structure

```text
DATA-VISUALIZER/
├── Backend/
│   └── src/main/java/com/project/FullStackVisualizer/
│       ├── controller/       # REST execution endpoint
│       ├── engine/           # Sorting, searching and tree engines
│       ├── model/            # Execution request, response and step models
│       └── service/          # Algorithm engine dispatch
└── frontend/
    └── src/
        ├── components/       # Dashboard, controls and visualizers
        ├── data/             # Algorithm and legend metadata
        ├── engines/          # Frontend execution-step handling
        ├── hooks/            # Visualizer state and algorithm runner
        ├── types/            # Array and tree types
        └── utils/            # Array and tree utilities
```

## Notes

- Binary Search expects a sorted input.
- The backend is responsible for generating execution steps; the frontend is responsible for presenting and controlling the visualization.
- This project is intended as an educational tool for exploring algorithm behavior, not as a benchmark of runtime performance.

## Author

**Harsh Agarwal** · [GitHub](https://github.com/no-usefun) · [LinkedIn](https://www.linkedin.com/in/no-usefun/)
