# CorePilot AI

An autonomous AI-powered system optimization platform that uses Reinforcement Learning (RL) to monitor system performance and dynamically adapt optimization strategies in real time.

## Overview

CorePilot AI continuously analyzes CPU, RAM, and disk utilization, learns from system behavior, and automatically adjusts optimization parameters to maintain efficient resource usage.

The platform combines system monitoring, machine learning, live decision-making, and interactive visualization into a single intelligent operations dashboard.

## Key Features

* Real-time CPU, RAM, and Disk monitoring
* Autonomous Reinforcement Learning agent
* Dynamic optimization using adaptive gamma tuning
* Live reward-based decision making
* Automated data collection and labeling pipeline
* Interactive React dashboard
* Flask-powered REST API
* Fault-tolerant supervisor for process management
* Training analytics and performance tracking

## Architecture

```text
System Metrics
      │
      ▼
Data Collector
      │
      ▼
Data Labeler
      │
      ▼
RL Trainer
      │
      ▼
Live RL Agent
      │
      ▼
Optimization Decisions
      │
      ▼
Flask API
      │
      ▼
React Dashboard
```

## Technology Stack

### Artificial Intelligence

* Python
* PyTorch
* NumPy

### System Monitoring

* psutil
* JSON / JSONL Logging

### Backend

* Flask
* Flask-CORS
* REST APIs

### Frontend

* React.js
* Axios
* Chart.js
* Tailwind CSS

### Development Tools

* Git
* GitHub
* Node.js
* npm

## Reinforcement Learning Design

### State Space

```text
[CPU Usage, RAM Usage, Gamma]
```

### Actions

```text
0 → Decrease Gamma
1 → Maintain Gamma
2 → Increase Gamma
```

### Reward Function

```text
reward = 100 - (0.6 × CPU + 0.3 × RAM + 0.1 × Disk)
```

### Objective

Learn an optimal policy that balances resource utilization while maximizing overall system efficiency.

## Project Structure

```text
CorePilot-AI/
│
├── data_collector.py
├── data_labeler.py
├── trainer.py
├── rl_agent_live.py
├── autosupervisor.py
├── app.py
│
├── data/
│   ├── system_logs.jsonl
│   └── system_logs.labeled.jsonl
│
├── logs/
│   ├── training_log.json
│   └── rl_live_log.jsonl
│
└── frontend/
    └── React Dashboard
```

## API Endpoints

| Endpoint      | Description                   |
| ------------- | ----------------------------- |
| /api/system   | System monitoring logs        |
| /api/live     | Live RL decisions and rewards |
| /api/training | Training history and metrics  |

## Dashboard Features

* Resource utilization charts
* Live RL actions
* Gamma adjustment tracking
* Reward visualization
* Training progress monitoring
* Historical analytics

## Future Roadmap

* Hardware-level optimization controls
* CPU and GPU frequency scaling
* Energy-efficient optimization policies
* Predictive workload management
* Multi-agent reinforcement learning
* Cloud deployment support
* Anomaly detection and alerting

