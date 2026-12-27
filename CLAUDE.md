# CLAUDE.md

judo (`judo-rai`): sampling-based MPC (predictive sampling, CEM, MPPI) on MuJoCo, with a browser GUI. Python, plus a
C++ pybind11 module (`mujoco_extensions`) that rolls out Spot with an ONNX locomotion policy.

## Build and run
- Environment: `pixi install --locked -e dev`; C++ module: `pixi run build` (needs `make` on the system).
- `judo task=<task> optimizer=<cem|mppi|ps>` serves the GUI on port 8080; `benchmark` prints planning times.
- Tests: `pytest` (`tests/test_run_mpc.py` needs a CUDA GPU). `run_mpc` (batched trajectories) also needs the `mjwarp` GPU environment.

## Architecture
- `judo/controller/controller.py`: `Controller.update_action()` samples knots, rolls out, scores, updates the spline.
- `judo/optimizers/`, `judo/tasks/`: algorithms and tasks; `overrides.py` files hold the defaults per task.
- `judo/simulation/`, `judo/utils/*rollout_backend.py`: simulation and threaded rollouts (one thread per rollout).
- `judo/app/dora/`: asynchronous simulation, controller and visualization nodes; `judo/configs/`: hydra dataflows.
- The LEAP tasks plan with a 0.01 s model and simulate with a 0.002 s model; the simulation node sleeps 0.01 s per step.
- Meshes are downloaded at first use from the GitHub release and from mujoco_menagerie.

## Docker (replication)
`docker build -t osrr/bdaiinstitute__judo:demo .`; the commands are in the header of `Dockerfile`.
- `docker/closed_loop.py`: synchronous headless closed loop, saves states; `docker/evaluate.py` judges them.
- `docker/plan_time.py`: planning times of Table II; `docker/run_benchmark.sh [switch]`: upstream benchmark.
- `docker/run_demo.sh` (default command) ends with `[demo] RESULT: PASS|FAIL`; `docker/run_tests.sh`: upstream tests.
