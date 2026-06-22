# OS Scheduling Algorithms Visualizer - Comprehensive Explanation

## 1. Project Overview

This project is an interactive web application that helps users visualize, simulate, and compare how different CPU scheduling algorithms work. It allows users to input a set of processes with their arrival times, burst times, and priorities, and then see exactly how the CPU decides which process to execute at any given time. The target audience includes computer science students learning operating systems concepts, educators who need a visual aid to teach scheduling, and software engineers preparing for technical interviews. The motivation behind building this was to create a hands-on, educational tool that demystifies abstract OS scheduling concepts by turning them into dynamic Gantt charts and real-time step-by-step simulations.

## 2. Tech Stack — In Detail

*   **React:** A JavaScript library for building user interfaces. In this project, React is responsible for the entire frontend view layer, managing the state of processes (e.g., adding/removing processes, selecting algorithms) and rendering complex components like the Gantt chart and process tables dynamically. It was chosen because its component-based architecture makes it easy to build reusable UI pieces and handle complex, constantly updating state (like in the real-time simulator).
*   **Vite:** A build tool that provides a faster and leaner development experience for modern web projects. It is used to bundle the React frontend. It was chosen over Create React App (CRA) because Vite offers significantly faster Hot Module Replacement (HMR) and optimized build times, making the developer experience much smoother.
*   **Tailwind CSS:** A utility-first CSS framework. It is used to style the entire application directly within the JSX files. It was chosen because it allows for rapid UI development without needing to write custom CSS classes in separate files, ensuring a consistent and responsive design (like the dark mode aesthetics used here).
*   **Framer Motion:** A production-ready motion library for React. It is used to add smooth animations to the Gantt chart blocks and UI transitions (like rows entering the table). It was chosen because it provides an easy, declarative API for complex animations, making the visualizations feel premium and dynamic.
*   **Node.js:** A JavaScript runtime built on Chrome's V8 engine. It serves as the runtime environment for the backend API.
*   **Express:** A minimal and flexible Node.js web application framework. It is used to build the REST API that receives process data from the frontend, routes it to the correct scheduling algorithm, and returns the computed results. It was chosen for its simplicity and the ease with which it handles HTTP requests and routing.
*   **REST API:** The architectural style used for communication between the React frontend and the Express backend. It was chosen because it cleanly separates the UI concerns from the heavy computational logic of the scheduling algorithms.

## 3. High-Level Architecture

The project follows a classic stateless Client-Server architecture. The frontend handles user inputs and visualizations, while the backend is a pure calculation engine.

```text
Browser (User Input)
       │
       ▼
React Frontend (App.jsx, Context)
       │
       ▼ (HTTP POST Request: JSON payload with processes & algorithm choice)
       │
REST API Endpoint (/api/schedule)
       │
       ▼
Express Server (server.js -> schedulerRoutes.js -> SchedulerController.js)
       │
       ▼
Algorithm Engine (e.g., sjf.js, srtf.js) -- Computes Gantt Chart & Stats
       │
       ▼ (HTTP Response: JSON with ganttChart array & processStats)
       │
React Frontend (GanttChart.jsx)
       │
       ▼
Browser (Renders animated Gantt chart and metrics)
```

**What is stateless about the API and why that matters?**
The backend API is completely stateless. It does not save any processes in a database or keep track of user sessions in memory between requests. Every time the frontend sends a request, it sends the *entire* list of processes. The backend computes the result and sends it back, then immediately forgets about it. This matters because it makes the backend incredibly easy to scale horizontally; any server can handle any request without needing synchronized session state.

## 4. Backend — Deep Dive (`server/`)

### `server.js` (Entry Point)
This is the root of the backend. It registers middleware: `express.json()` to parse incoming JSON bodies, `cookieParser()`, and `cors()` to allow requests from the frontend running on `http://localhost:5173`. It mounts the scheduling routes at `/api/schedule` and starts the server listening on port 5000.

### `routes/schedulerRoutes.js`
This file defines a single Express Router with one POST endpoint: `/`. When a POST request hits `/api/schedule/`, it passes the request to the `scheduleProcesses` controller function.

### `controllers/SchedulerConroller.js`
This controller receives the HTTP POST request.
*   **Inputs:** It extracts `algorithm` (string), `processes` (array of objects), and `timeQuantum` (number, used for RR) from `req.body`.
*   **Logic:** It validates the input format. Then, using a `switch` statement on the `algorithm` string (e.g., "SJF", "FCFS"), it calls the corresponding algorithm function imported from the `algorithms/` directory.
*   **Returns:** It returns the computed result as a JSON response to the client.

### `algorithms/` (The Core Logic)

#### `fcfs.js` (First Come First Serve)
*   **Category:** Non-preemptive.
*   **Concept:** The CPU serves processes strictly in the order they arrive.
*   **Inputs:** `processesInput` (array of Process objects).
*   **Step-by-step logic:**
    1. Copies and sorts processes by `arrivalTime`.
    2. Iterates through the sorted processes.
    3. For each, calculates `startTime` as the maximum of the `currentTime` or the process's `arrivalTime` (in case the CPU was idle).
    4. Calculates `endTime` as `startTime + burstTime`. Updates `currentTime`.
    5. Pushes a block to `ganttChart` and calculates stats (completion, turnaround, waiting time).
*   **Output:** Returns an object containing `ganttChart` (array of time blocks), `processStats`, `averageWaitingTime`, and `averageTurnaroundTime`.

#### `sjf.js` (Shortest Job First)
*   **Category:** Non-preemptive.
*   **Concept:** Among all processes currently in the ready queue, pick the one with the smallest burst time. Once started, it runs to completion.
*   **Inputs:** `processesInput`.
*   **Step-by-step logic:**
    1. Uses a `while` loop running until `completed` equals `n` (total processes).
    2. Filters processes to find `available` ones (arrival time <= `currentTime` and not yet completed).
    3. Sorts `available` processes by `burstTime` ascending.
    4. If none are available, increments `currentTime` (idle time).
    5. Otherwise, picks the first available process, executes it completely (`currentTime += burstTime`), updates stats, marks it completed, and records a Gantt chart block.
*   **Output:** Object with Gantt chart and stats.

#### `srtf.js` (Shortest Remaining Time First)
*   **Category:** Preemptive.
*   **Concept:** Like SJF, but if a new process arrives with a shorter burst time than the currently running process's *remaining* time, the CPU switches to the new process.
*   **Inputs:** `processesInput`.
*   **Step-by-step logic:**
    1. Maintains a `remainingTime` dictionary for each process.
    2. In a `while` loop, filters available processes and sorts them by `remainingTime` (ties broken by arrival time).
    3. If none available, jumps `currentTime` to the next arrival.
    4. Picks the process with the shortest remaining time and executes it for exactly **1 time unit**.
    5. `currentTime++`, `remainingTime--`.
    6. If a process's `remainingTime` hits 0, marks it completed and updates turnaround/waiting stats.
    7. Gantt chart blocks are stitched together by tracking `lastProcess`; if the current process differs from the last, it closes the previous Gantt block and starts a new one.
*   **Output:** Object with Gantt chart and stats.

#### `priorityNonPreemptive.js`
*   **Category:** Non-preemptive.
*   **Concept:** Runs the available process with the highest priority to completion (lower number = higher priority).
*   **Inputs:** `processesInput`.
*   **Step-by-step logic:** Filters arrived processes, sorts them by `priority` (ascending), then `arrivalTime`. Executes the top process entirely, updating `currentTime` by its full `burstTime`.
*   **Output:** Object with Gantt chart and stats.

#### `priorityPreemptive.js`
*   **Category:** Preemptive.
*   **Concept:** Like priority non-preemptive, but checks priority at every time unit. If a higher priority process arrives, it preempts the current one.
*   **Inputs:** `processesInput`.
*   **Step-by-step logic:** Maintains `remainingTime`. Loops time unit by unit. Sorts available processes by `priority`. Executes the highest priority process for 1 unit. Stitches Gantt chart segments together similarly to SRTF.
*   **Output:** Object with Gantt chart and stats.

#### `hrrn.js` (Highest Response Ratio Next)
*   **Category:** Non-preemptive.
*   **Concept:** Designed to prevent starvation of long jobs by factoring in how long a job has been waiting. Ratio = (WaitingTime + BurstTime) / BurstTime.
*   **Inputs:** `processesInput`.
*   **Step-by-step logic:** Loops until all completed. For all arrived processes, dynamically calculates `responseRatio` based on current `waitingTime` (`currentTime - arrivalTime`). Sorts by ratio descending, picks the highest, and executes it fully.
*   **Output:** Object with Gantt chart and stats.

#### `roundRobin.js` (Round Robin)
*   **Category:** Preemptive.
*   **Concept:** Each process gets a small unit of CPU time (time quantum). If it hasn't finished by the end of its quantum, it's pushed to the back of the ready queue.
*   **Inputs:** `processesInput`, `timeQuantum`.
*   **Step-by-step logic:**
    1. Uses a FIFO `queue`. Initially pushes processes that have arrived at time 0.
    2. Pops `current` from the queue.
    3. Executes it for `Math.min(timeQuantum, remainingBurstTime)`.
    4. Advances `currentTime`.
    5. Pushes a Gantt block.
    6. Crucially, checks for any *newly arrived* processes during this execution and pushes them to the queue *before* pushing the currently preempted process back onto the queue (if it has remaining time).
*   **Output:** Object with Gantt chart and stats.

#### Worked Example Output (SJF)
Given P1(Arrival 0, Burst 7) and P2(Arrival 2, Burst 4):
Output `ganttChart` looks like:
`[{ processId: 'P1', startTime: 0, endTime: 7 }, { processId: 'P2', startTime: 7, endTime: 11 }]`

## 5. Frontend — Deep Dive (`client/src/`)

*   **`main.jsx` & `App.jsx`:** The roots of the React application. `main.jsx` wraps the app in `BrowserRouter` and `SchedulingProvider` (Context). `App.jsx` defines the routes using React Router (Home, Visualize, Compare, Simulator).
*   **`SchedulingContext.jsx`:** A React Context provider that acts as the global state store. It holds the `processes` array, `selectedAlgorithm`, and comparison data. It uses `localStorage` to persist processes so data isn't lost on refresh.
*   **`pages/Home.jsx`:** The landing page rendering the hero section and routing cards using `framer-motion` for entrance animations.
*   **`pages/RealTimeSimulatorPage.jsx`:** A dedicated page for the simulator. It includes a process configuration table (similar to Visualize) but renders the `RealTimeSimulator` component instead of static charts.
*   **`components/ProcessForm.jsx`:** The core input form. It maps over the `processes` state to render input rows. It handles adding/removing processes and makes the `axios.post` call to the backend when the "Run" button is clicked. If results are received, it renders the `GanttChart` component below.
*   **`components/GanttChart.jsx`:** Receives `ganttChart` and `processStats` as props. It generates distinct colors for each process ID. It maps over the `ganttChart` array to render colored div blocks sequentially using horizontal flexbox, acting as the visual timeline.
*   **`components/CompareAlgorithms.jsx`:** Allows selecting multiple algorithms via checkboxes. When run, it fires multiple `axios.post` requests (one per algorithm) in a loop, aggregates the `averageWaitingTime` and `averageTurnaroundTime`, and displays them side-by-side in cards.
*   **`components/RealTimeSimulator.jsx`:** A complex, stateful component that executes scheduling algorithms entirely in the frontend using `setInterval`. It maintains its own local state (`currentTime`, `readyQueue`, `processStates`) and uses `useRef` heavily to access the latest state inside the interval closure.
*   **API Calls:** All external API calls occur in `ProcessForm.jsx` and `CompareAlgorithms.jsx` using `axios.post("http://localhost:5000/api/schedule", payload)`. The payload looks like `{ algorithm: "FCFS", processes: [...], timeQuantum: 2 }`.

## 6. Frontend–Backend Interaction Flow

### A. Visualize a Single Algorithm
1.  User enters data in `ProcessForm.jsx`, updating the global `processes` context state.
2.  User selects an algorithm from `AlgorithmSelector.jsx`.
3.  User clicks "Run". `ProcessForm` calls `runScheduling()`.
4.  Frontend sends a POST request via Axios to `http://localhost:5000/api/schedule` containing `{ algorithm: "SJF", processes: [...] }`.
5.  Express routes the request to `SchedulerController.js`.
6.  Controller switch statement calls `sjf(processes)`.
7.  `sjf()` computes the timeline and returns the `ganttChart` and stats.
8.  Controller sends this object as a JSON response.
9.  Frontend receives data, sets `result` state in `ProcessForm`.
10. `ProcessForm` conditionally renders `GanttChart.jsx`, passing the data down as props.
11. `GanttChart` renders animated blocks using `framer-motion`.

### B. Compare Multiple Algorithms
Follows the same flow, but `CompareAlgorithms.jsx` loops over the `selectedAlgorithms` array and awaits multiple POST requests one after another, aggregating the summary statistics to display in comparison cards.

### C. Real-Time Simulator
Unlike A and B, **the Real-Time Simulator does NOT make API calls to the backend.**
The simulation logic is entirely re-implemented in the frontend inside `RealTimeSimulator.jsx`. It uses a `setInterval` hook (driven by the speed slider) to tick `currentTime` forward. At each tick, an `executeStepRef` function evaluates which process should be running based on the selected algorithm, updates queues, and forces a re-render to animate the visual state changes.

## 7. Scheduling Algorithms — Conceptual Reference

*   **FCFS (First Come First Serve)**
    *   **Concept:** Executes jobs in exact arrival order.
    *   **Type:** Non-Preemptive.
    *   **Best for:** Batch systems where job order matters.
    *   **Drawbacks:** Convoy effect (short jobs get stuck behind long ones).
    *   **Definition:** "A simple FIFO queue approach where the CPU serves processes strictly based on arrival time."
*   **SJF (Shortest Job First)**
    *   **Concept:** Picks the process with the smallest burst time.
    *   **Type:** Non-Preemptive.
    *   **Best for:** Batch systems where execution times are known in advance.
    *   **Drawbacks:** Starvation (long jobs may never run if short jobs keep arriving).
    *   **Definition:** "An algorithm that minimizes average waiting time by always executing the shortest available job next."
*   **SRTF (Shortest Remaining Time First)**
    *   **Concept:** Preemptive version of SJF.
    *   **Type:** Preemptive.
    *   **Best for:** Interactive environments needing quick response for short tasks.
    *   **Drawbacks:** Context switching overhead; starvation for long jobs.
    *   **Definition:** "A preemptive algorithm that always schedules the process with the least amount of remaining execution time."
*   **Priority (Non-Preemptive & Preemptive)**
    *   **Concept:** Highest priority (lowest integer) runs next.
    *   **Type:** Both variants implemented.
    *   **Best for:** Systems where certain tasks (like OS interrupts) are strictly more important.
    *   **Drawbacks:** Starvation of low-priority tasks (solved by Aging).
    *   **Definition:** "Scheduling based on assigned priority tiers, where higher-priority tasks jump the queue."
*   **HRRN (Highest Response Ratio Next)**
    *   **Concept:** Ratio = (Wait time + Burst time) / Burst time.
    *   **Type:** Non-Preemptive.
    *   **Best for:** Balancing short jobs with fairness for long jobs.
    *   **Drawbacks:** Cannot be preempted; requires knowing burst times.
    *   **Definition:** "A non-preemptive algorithm that prevents starvation by factoring a job's waiting time into its priority."
*   **Round Robin**
    *   **Concept:** Cyclic execution using a fixed time slice (quantum).
    *   **Type:** Preemptive.
    *   **Best for:** Time-sharing systems (like desktop OSs) requiring fairness and responsiveness.
    *   **Drawbacks:** If quantum is too small, high context switch overhead. If too large, degenerates to FCFS.
    *   **Definition:** "A time-sharing algorithm that gives every process an equal slice of CPU time in a circular queue."

## 8. Key Data Structures

**Process Object (Frontend & Backend Input)**
```json
{
  "id": "P1",
  "arrivalTime": 0,
  "burstTime": 5,
  "priority": 2
}
```

**Gantt Chart Entry**
```json
{
  "processId": "P1",
  "startTime": 0,
  "endTime": 5
}
```

**API Request Body**
```json
{
  "algorithm": "RR",
  "processes": [
    { "id": "P1", "arrivalTime": 0, "burstTime": 5, "priority": 1 }
  ],
  "timeQuantum": 2
}
```

**API Response Body**
```json
{
  "ganttChart": [
    { "processId": "P1", "startTime": 0, "endTime": 2 }
  ],
  "processStats": [
    {
      "id": "P1",
      "arrivalTime": 0,
      "burstTime": 5,
      "completionTime": 7,
      "turnaroundTime": 7,
      "waitingTime": 2,
      "priority": 1
    }
  ],
  "averageWaitingTime": 2.0,
  "averageTurnaroundTime": 7.0
}
```

## 9. Project Structure Map

```text
os-algos/
├── server/
│   ├── server.js                        // Express initialization, middleware, entry point
│   ├── package.json                     // Backend dependencies (express, cors, nodemon)
│   ├── routes/
│   │   └── schedulerRoutes.js           // Defines the /api/schedule endpoint
│   ├── controllers/
│   │   └── SchedulerConroller.js        // Receives request, calls correct algorithm, returns JSON
│   └── algorithms/
│       ├── fcfs.js                      // First Come First Serve logic
│       ├── sjf.js                       // Shortest Job First logic
│       ├── srtf.js                      // Shortest Remaining Time First logic
│       ├── priorityNonPreemptive.js     // Priority Non-Preemptive logic
│       ├── priorityPreemptive.js        // Priority Preemptive logic
│       ├── hrrn.js                      // Highest Response Ratio Next logic
│       └── roundRobin.js                // Round Robin logic
└── client/
    ├── index.html                       // HTML template
    ├── package.json                     // Frontend dependencies (react, tailwind, framer-motion)
    ├── vite.config.js                   // Vite bundler configuration
    └── src/
        ├── main.jsx                     // React DOM render, Router setup
        ├── App.jsx                      // Route definitions (/, /visualize, etc.)
        ├── SchedulingContext.jsx        // Global state management (processes list)
        ├── index.css                    // Tailwind imports, global CSS variables
        ├── App.css                      // Legacy/Component specific CSS
        ├── pages/
        │   ├── Home.jsx                 // Landing page UI
        │   └── RealTimeSimulatorPage.jsx// Page wrapper for simulator and input table
        └── components/
            ├── Navbar.jsx               // Top navigation bar
            ├── Card.jsx                 // Reusable UI card for home page
            ├── ProcessForm.jsx          // Input table, adds/removes processes, calls API
            ├── AlgorithmSelector.jsx    // Dropdown to pick algorithm & time quantum
            ├── GanttChart.jsx           // Renders animated colored blocks and stats table
            ├── Visualize.jsx            // Wrapper for ProcessForm on visualize route
            ├── CompareAlgorithms.jsx    // Checkbox UI, runs multiple algorithms, compares stats
            └── RealTimeSimulator.jsx    // Frontend-only tick-based state machine for live animation
```

## 10. Common Interview Questions — with Answers

**"Walk me through this project."**
"This is a full-stack web app I built to visualize CPU scheduling algorithms. The frontend is built with React, Vite, and Tailwind, and uses Context for state management. Users input process parameters, which are sent via a REST API to an Express.js backend. The backend is a stateless engine that computes the scheduling logic—like FCFS or Round Robin—and returns a timeline array. The React frontend then takes that array and renders an animated Gantt chart using Framer Motion. I also built a frontend-only real-time simulator that visually ticks through the algorithms step-by-step."

**"Why did you use a backend instead of doing all computation in the frontend?"**
"While the frontend *could* handle this computation (and actually does for the real-time simulator), separating it into a Node/Express backend demonstrates a proper Client-Server architecture. It keeps the frontend lightweight, creates a clear separation of concerns, and establishes a stateless REST API that could theoretically be consumed by other clients, like a mobile app or a CLI tool."

**"How does the Gantt chart work?"**
"The backend returns an array of objects, where each object represents a block of execution time (e.g., `{ processId: 'P1', startTime: 0, endTime: 3 }`). In React, the `GanttChart` component maps over this array. It assigns a unique color to each `processId` using a helper function, and renders a flexbox row of `motion.div` elements. The width and labels are derived directly from the start and end times provided by the backend."

**"What is the difference between preemptive and non-preemptive scheduling? How is that handled in your code?"**
"Non-preemptive algorithms, like SJF, let a process run to completion once it gets the CPU. Preemptive ones, like SRTF, can interrupt a running process if a more favorable one arrives. In my code, non-preemptive logic (like `sjf.js`) simply adds `burstTime` to `currentTime` in one go. Preemptive logic (like `srtf.js`) increments `currentTime` by 1 unit inside a `while` loop, checking the ready queue at every single tick to see if a context switch is needed."

**"How would you scale this project?"**
"Since the backend API is completely stateless, scaling horizontally is trivial. I could deploy the Node app across multiple containers (like Docker on AWS ECS or Kubernetes) behind a load balancer. Any container can handle any request. For the frontend, I would serve the built static Vite assets via a global CDN like Cloudflare or AWS CloudFront."

**"What was the hardest part of building this?"**
"Implementing the Real-Time Simulator was challenging. Unlike the static backend algorithms that calculate everything instantly, the simulator had to maintain complex visual state (ready queue, waiting queue, running process) and update it accurately on a `setInterval` tick. Managing stale closures in React's `useEffect` when dealing with intervals required careful use of `useRef` to ensure the interval always had access to the latest state of the queues."

**"How does the real-time simulator work?"**
"It runs entirely in the frontend. It uses a `setInterval` timer (with adjustable speed). At each tick, it executes a function that checks for newly arrived processes, updates waiting times, and executes the specific algorithm's selection logic to pick the next process. It updates React state (`processStates`, `readyQueue`, `currentTime`), which forces a re-render, creating the illusion of live execution."

**"What does your REST API look like and why is it stateless?"**
"It's a single POST endpoint `/api/schedule`. It expects a JSON payload with an array of processes and the chosen algorithm. It returns the computed Gantt chart and stats. It's stateless because it doesn't rely on database sessions or server memory between requests. Every request is self-contained. This makes the system resilient, easy to test, and perfectly scalable."
