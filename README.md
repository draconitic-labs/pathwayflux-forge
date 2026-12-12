# PathwayFlux Forge

PathwayFlux Forge lets you draw a small metabolic pathway and see how concentrations and reaction rates change over time. The app runs on your computer. A React canvas shows the model while a Python service uses SciPy to solve its equations.

## Run the demo

You need Python 3.12 or newer, Bash, curl and a version of Node.js that Vite supports. The current lockfile accepts Node.js 20.19 or later in the 20.x series, or 22.12 and newer.

Run this command from the repository root.

```bash
./scripts/start.sh
```

On the first run, the script creates `backend/.venv` and installs the dependencies. It uses the frontend lockfile and skips package installation scripts. Open [the app](http://127.0.0.1:5173) when both servers have started. The API listens on `127.0.0.1:8741`.

The demo opens a shortened model of glycolysis. Node size represents concentration. Wider arrows show greater flux through a reaction. Replay the timeline to compare the baseline with the hexokinase mutant and the inhibited phosphofructokinase (PFK) scenario.

The model follows glucose → G6P → FBP → GAP → pyruvate. It holds ATP and ADP constant, represents citrate as a competitive inhibitor of PFK and uses Hill kinetics for pyruvate kinase. The [demo assumptions](backend/projects/demo-glycolysis/ASSUMPTIONS.md) describe the units and simplifications.

## Edit and compare models

Add metabolites, enzymes, reactions, cofactors, inhibitors and compartments in the editor. Each scenario records its own parameter overrides. You can vary a parameter across several runs, change it at a chosen time or measure how sensitive an output is to a small change.

The equation inspector shows each reaction's rate law and each metabolite's mass balance. Saved projects pair `pathwayflux.json` with `ASSUMPTIONS.md`. Reports are available in Markdown and JSON.

## How the simulation works

A reaction's rate depends on its rate law and the current concentrations. For each metabolite, the solver adds the rates of reactions that produce it and subtracts those that consume it. Each contribution is weighted by the metabolite's coefficient in that reaction. Boundary concentrations stay fixed.

SciPy's `solve_ivp` integrates these ordinary differential equations. The default method is LSODA. RK45, BDF and Radau are also available. Local sensitivity compares the relative change in an output with the small relative change in a parameter that caused it.

### Rate laws

The editor supports mass action, Michaelis–Menten kinetics, competitive, non-competitive and uncompetitive inhibition, Hill kinetics and custom arithmetic.

A custom expression can contain up to 500 characters. Use numbers, metabolite names, parentheses, the operators `+ - * / **` and the parameters `kf`, `kr`, `Vmax`, `Km`, `Km_product`, `Ki`, `n_hill` and `K_half`.

The app checks syntax, allowed operations, names and length before integration. A malformed expression or a nonfinite initial rate stops the run and identifies the reaction. The evaluator handles division by zero and overflow separately. Both give zero flux at that state, so a run can start even when both terms in a denominator are zero.

## Start the servers separately

Use two terminals, each starting in the repository root. Start the FastAPI service in the first.

```bash
cd backend
python3 -m venv .venv
.venv/bin/pip install -r requirements.txt
PYTHONPATH=. .venv/bin/uvicorn app.main:app --host 127.0.0.1 --port 8741
```

Start the Vite development server in the second.

```bash
cd frontend
npm ci --ignore-scripts
npm run dev -- --host 127.0.0.1 --port 5173
```

Vite sends requests under `/api` to the Python service. The development and preview servers omit cross-origin resource sharing (CORS) headers. The API accepts only `127.0.0.1` and `localhost` as host names.

## Test and build

After setup, run each block from the repository root.

```bash
cd backend
.venv/bin/pip install -r requirements-dev.txt
.venv/bin/python -m pytest -q
```

```bash
cd frontend
npm run build
```

## Code and API

[`backend/app/main.py`](backend/app/main.py) defines the routes. The [engine](backend/app/engine/) handles the equations and simulations. [Models](backend/app/models/) define the project format, and [services](backend/app/services/) handle saved projects, the demo and reports. The [frontend](frontend/) contains the React app.

| Method | Path | Result |
| --- | --- | --- |
| GET | `/api/health` | Service status |
| GET, POST, PUT, DELETE | `/api/projects…` | Read, save, update or delete projects |
| POST | `/api/simulate` | Concentrations and rates over time |
| POST | `/api/sweep` | Results across parameter values |
| POST | `/api/sensitivity` | Local relative sensitivity |
| POST | `/api/compare` | Results for several scenarios |
| POST | `/api/perturb` | Results before and after a change |
| POST | `/api/equations` | Rate laws and mass balances |
| POST | `/api/report` | Markdown or JSON report |

## License

The code uses the [MIT License](LICENSE). The bundled DM Sans and JetBrains Mono fonts from Fontsource use the SIL Open Font License 1.1.
