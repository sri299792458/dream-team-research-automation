# Dream Team: Dynamic Multi-Agent Framework for Research Automation

This project implements a multi-agent research system where a Principal Investigator dynamically assembles and evolves a team of domain specialists to solve data science problems.

## Quick Start

### Prerequisites

- Python 3.10+
- Gemini API key
- Semantic Scholar API key

### Installation

```bash
git clone <your-repo-url>
cd dream-team-research-automation
pip install -r requirements.txt
pip install -e .
```

### Environment Variables

```bash
export GEMINI_API_KEY=your_gemini_key_here
export SEMANTIC_SCHOLAR_API_KEY=your_semantic_scholar_key_here
```

### Data Setup

Place [AgentDS](https://agentds.org/domains/food) Food Production data in:

```text
experiments/agentds_food/data/FoodProduction/
|-- batches_train.csv
|-- batches_test.csv
|-- products.csv
|-- sites.csv
`-- regions.csv
```

### Run

```bash
cd experiments/agentds_food
python run_autonomous_experiment.py
```

## Project Structure

```text
dream-team-research-automation/
|-- src/dream_team/
|   |-- agent.py
|   |-- orchestrator.py
|   |-- evolution_agent.py
|   |-- grounded_evolution.py
|   |-- meetings.py
|   |-- executor.py
|   |-- research.py
|   |-- context.py
|   |-- context_builder.py
|   |-- llm.py
|   `-- event_store.py
|-- experiments/agentds_food/
|   |-- run_autonomous_experiment.py
|   `-- data/
|-- requirements.txt
|-- stat_8105_final_report_sri.pdf
`-- README.md
```

## How It Works

1. The PI explores the problem and recruits specialists.
2. Agents discuss the approach in structured meetings.
3. A coding agent translates the plan into executable Python.
4. Code runs in a sandbox with automatic error recovery.
5. The PI reflects on results and updates team memory.
6. The system prunes or expands the team based on fitness and coverage gaps.

## Key Features

- dynamic team composition
- Semantic Scholar-grounded agent personas
- Reflexion-style memory
- heuristic team evolution
- automatic error recovery during execution

## Output

Results are written under `experiments/agentds_food/results/autonomous_shelf_life/`, including:

- iteration summaries
- agent-generated code
- meeting transcripts
- agent state snapshots
- event logs
- a final summary
