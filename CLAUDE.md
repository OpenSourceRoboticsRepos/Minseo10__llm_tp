# CLAUDE.md

Guidance for working in this repository.

## What it is

Code of "Fast and Accurate Task Planning using Neuro-Symbolic Language Models and Multi-level Goal Decomposition"
(ICRA 2025). GPT-4o splits a PDDL goal into subgoals. Each subgoal is then solved by Fast Downward ("Symbolic LLM") or by
MCTS over a tree of plans sampled from GPT-4o ("MCTS LLM"). Baselines: Fast Downward alone and chain-of-thought.
Plain Python 3.9, no ROS. The vision and robot parts of the paper are not here.

## Run (upstream way)

Needs Fast Downward, the VAL binary `Validate` on the PATH, and an OpenAI key in `config.json`. All scripts use relative
paths, so run them from `scripts/`:

```
python run_fd.py --domain barman --planner seq-opt-fdss-1 --sizes 2 3 --path <fast-downward.py>
python run_subgoal.py --model gpt-4o --domain barman --subgoal_planner symbolic-llm --sizes 2 3 --path <fast-downward.py>
python run_subgoal.py --model gpt-4o --domain barman --subgoal_planner mcts-llm --ns 3 4 5 --sizes 2 3
python run_llm.py --model gpt-4o --domain barman --temperature 0.0 --sizes 2 3
```

## Architecture

- `scripts/subgoal.py`: subgoal request, then `solve_symbolic_llm` or `solve_mcts_llm`, one subgoal after the other.
- `scripts/tree_generation.py`: plan sampling, `apply_action` (precondition check, state update), state tree.
- `scripts/mcts.py`: selection, rollout and backpropagation on the fixed tree. `scripts/tree.py`: networkx tree.
- `scripts/symbolic.py`: calls Fast Downward (1000 s search limit) and VAL through the shell.
- `utils/prompts.py`: all prompts, filled with the example problems and plans of `experiments/`.
- `utils/llm_functions.py`: HTTP request to OpenAI; action weights from token log probabilities.
- `experiments/<domain>/problem/<domain><n>_1.pddl`: the evaluated problems, one per size (the paper used 30).
- Plans and `summary.txt` are written under `experiments/<domain>/plan/`.

## Docker (added for the replication)

```
docker build -t osrr/minseo10__llm_tp:demo .
docker run --rm osrr/minseo10__llm_tp:demo                     # no LLM, CPU only, a few minutes
docker run --rm -e DEMO_FULL=1 osrr/minseo10__llm_tp:demo      # all sizes, about two hours
docker run --rm --gpus all -e NVIDIA_DRIVER_CAPABILITIES=all -v "$PWD/models:/models" \
    osrr/minseo10__llm_tp:demo docker/run_llm.sh               # free local model in place of GPT-4o
```

- `docker/demo.py`: runs the upstream scripts per domain and size, checks the plans with VAL, prints the result.
- `docker/llm_shim.py`: replaces `requests.post`; answers come from a fixed rule, a script or a local server, never from OpenAI.
- `docker/run_llm.sh`: starts llama.cpp with a downloaded model, then `demo.py`.
