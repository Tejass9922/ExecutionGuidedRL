# Execution Guided RL

A reinforcement learning environment for program repair. A policy can inspect source files, apply candidate patches, run tests, or stop. The reward combines test pass rate with the cost of tool calls and elapsed time.

## Environment

Each episode starts with a fresh copy of a task repository. The Python environment exposes one action per candidate diff plus three actions for reading a file, running pytest, and ending the episode. Candidate patches include distractors.

A test action earns the fraction of tests that pass. Other actions receive no test credit. Each tool call incurs a fixed penalty, and elapsed time adds a separate cost. The [environment](python/tu_agent/env/tool_env.py) computes the reward after each step.

## Baselines

- [Random policy](python/tu_agent/agents/random_agent.py) samples actions without learning.
- [Tabular Q-learning](python/tu_agent/agents/q_learning.py) updates action values from the observed reward and the maximum next-state value. Terminal transitions use the immediate reward alone.

## Run locally

From the repository root, with Python, Rust, and Cargo installed:

```bash
(cd rust/sandbox_runner && cargo build --release)
python -m venv .venv
source .venv/bin/activate
python -m pip install -U pip
python -m pip install -e ./python
python -m tu_agent.scripts.run_episode --task bugfix_1 --agent random
python -m tu_agent.scripts.train_qlearn --task bugfix_1 --episodes 2000
```

## Execution

The [Rust runner](rust/sandbox_runner) reads files, applies unified diffs, and runs commands with a wall-clock timeout. On Unix it also limits CPU time, address space, and open files. Path checks apply to file operations. Run untrusted code in a separate container or virtual machine because subprocesses can access resources outside the task directory.

## Add a task

Create a directory under [tasks](tasks) with source files in `src/`, tests in `tests/`, and candidate diffs in `patches.json`. Use [bugfix_1](tasks/bugfix_1) as a template.

## License

MIT
