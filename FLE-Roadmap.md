Welcome to the Factorio Learning Environment Roadmap.

## June

### Week of June 29th
- implement proper logging
- Get mine-dojo like seamless pip integration
- publish fle to pypi.prg

#### restructure code base around new gym environment

* requirements.txt files

* data moved to root

* docs/leaderboard moved to gh_pages

* max_assistant_length

* Legacy Task-Based Configuration/Legacy parts of repo

* Adopt Neel's structure with one tweak - move examples/ to top level ask harshit.

* Top level examples that are decoupled from fle - add examples/{agents/eval} for implementation examples not part of module install.

* Remove unused code: given the restructuring its clear that a lot of code has been broken and needs to either be fixed or be removed. For example /data and many submodules in /eval either need a workflow which will help me confirm they work as intended or we need to come to a decision and remove them.

* Fix the rocket test: Either make it deterministic or remove.

* fle/env/tools/agent/connect_entities/server.lua uncommented

## July

- 2000 stars across the org
- Do training runs for our own FLE models
- release CLI tool for effortless leaderboard testing
- determine whether claude plays factorio will happen

### Week of July 6th

- support multi-agent integration with an oxford researcher
- determine whether or not 2.x integration will happen
- https://github.com/JackHopkins/factorio-learning-environment/issues/252
- https://github.com/JackHopkins/factorio-learning-environment/issues/248
- https://github.com/JackHopkins/factorio-learning-environment/issues/251
#### python package
* My assumption is that users will start a new project, import FLE, use env = gym.make("Lab") and then feed it some configuration, and use env.run() which would spin up the container (maybe pull down the image) and handle all of the complex handling. So the user wouldn't even need to know what was in the FLE codebase.
* this sounds good apart from our current config.json setup requiring FLE codebase knowledge, and the aforementioned .env files. Please discuss this at tonights meeting

**Best practices from other Python packages:**

---

### 1. **Config Files**

- **Ship example configs as package data** (e.g. `config.example.yaml`, `default_config.json`)
- **Expose a CLI command** to copy these to the user’s working directory (e.g. `mytool init` or `mytool config generate`)
- **Allow user to override config location** via CLI flag or env var (e.g. `--config path/to/config.json` or `MYTOOL_CONFIG=...`)
- **Use sensible defaults** if config is missing

**Examples:**  
- `mlflow`: `mlflow server --default-artifact-root ...` (uses default config, can override)
- `dvc`: `dvc init` creates `.dvc/config`
- `jupyter`: `jupyter notebook --generate-config` creates `~/.jupyter/jupyter_notebook_config.py`

---

### 2. **.env and Environment Variables**

- **Ship a `.env.example` or similar template**
- **Document required variables** in README and error messages
- **Load `.env` automatically** (using `python-dotenv`) if present in CWD
- **Allow all config via env vars** as fallback/override
- **Fail with clear error if required env vars are missing**

**Examples:**  
- `python-dotenv` is used by many projects (e.g. `openai`, `fastapi` templates)
- `django-environ` for Django projects
- `prefect` and `mlflow` both support env var config

---

### 3. **CLI Bootstrapping**

- **Provide a CLI command to scaffold config and .env**  
  (e.g. `mytool init` or `mytool setup`)
- **Print next steps** (e.g. “Edit .env and fill in your API keys”)

---

### 4. **Summary Table**

| Practice                | Example Packages      | FLE Should...                |
|-------------------------|----------------------|------------------------------|
| Ship example configs    | jupyter, dvc, mlflow | Include in package data      |
| CLI to copy/init config | jupyter, dvc         | Add `fle init`               |
| .env template           | openai, fastapi      | Include `.example.env`       |
| Auto-load .env          | openai, fastapi      | Use `python-dotenv`          |
| Env var fallback        | mlflow, prefect      | Support for all config       |
| Clear error on missing  | all good packages    | Print helpful error messages |

---

**TL;DR:**  
- Ship example configs and .env in the package  
- Provide a CLI to scaffold/copy them  
- Auto-load .env, allow env var overrides  
- Print clear errors if missing

This is the industry standard for Python tools with config/env needs.

Read file: pyproject.toml
Ran tool
Ran tool
Read file: fle/eval/algorithms/independent/run_config_example_open_play.json
Read file: fle/eval/algorithms/independent/run_config_example_lab_play.json
Ran tool
Read file: fle/eval/tasks/task_definitions/open_play.json
Read file: .example.env
Search files...
# FLE Packaging Report: Making Workflow Seamless

## Current State Analysis

**Current packaging excludes critical files:**
- JSON configs are excluded via `"*.json"` in `exclude` list
- `.env` template is excluded via `"*.txt"` 
- Task definitions are excluded
- Docker setup scripts are excluded

**Result:** Users must manually fetch configs from GitHub after PyPI install.

## Recommended Solution: Package Data Files

### 1. **Include Essential Files in Package**

```toml
[tool.hatch.build]
exclude = [
    # ... existing excludes ...
    # Remove these lines:
    # "*.json",
    # "*.txt", 
    # "*.yml",
    # "*.yaml",
]

# Add package data configuration
[tool.hatch.build.targets.wheel]
packages = ["fle"]
include = [
    "fle/eval/tasks/task_definitions/*.json",
    "fle/eval/algorithms/independent/run_config_example_*.json", 
    ".example.env",
    "fle/cluster/local/run-envs.sh",
    "fle/cluster/docker/Dockerfile",
]
```

### 2. **Add CLI Commands for Setup**

```python
# fle/cli.py
import click
import shutil
from pathlib import Path
import importlib.resources

@click.group()
def cli():
    pass

@cli.command()
def init():
    """Initialize FLE workspace with config files"""
    # Copy .env template
    # Copy example run configs  
    # Create .fle directory
    # Setup SQLite DB
    pass

@cli.command() 
def docker_setup():
    """Setup Docker Factorio containers"""
    pass
```

### 3. **Package Structure After Changes**

```
factorio-learning-environment/
├── fle/
│   ├── __init__.py
│   ├── run.py
│   ├── cli.py  # NEW
│   ├── eval/
│   │   ├── tasks/task_definitions/*.json  # INCLUDED
│   │   └── algorithms/independent/run_config_example_*.json  # INCLUDED
│   └── cluster/local/run-envs.sh  # INCLUDED
├── .example.env  # INCLUDED
└── pyproject.toml
```

### 4. **Seamless Workflow**

**After PyPI install:**
```bash
# 1. Install package
uv add factorio-learning-environment

# 2. Initialize workspace (copies configs, creates .env)
fle init

# 3. Setup Docker containers  
fle docker-setup

# 4. Run experiment
fle run --run_config=run_config_example_open_play.json
```

### 5. **Implementation Details**

**Package data access:**
```python
import importlib.resources

def get_package_data():
    with importlib.resources.files('fle') as pkg:
        return {
            'env_template': pkg / '.example.env',
            'run_configs': pkg / 'eval' / 'algorithms' / 'independent',
            'task_defs': pkg / 'eval' / 'tasks' / 'task_definitions',
        }
```

**CLI init command:**
```python
@cli.command()
def init():
    """Initialize FLE workspace"""
    # Create .fle directory
    Path('.fle').mkdir(exist_ok=True)
    
    # Copy .env template
    if not Path('.env').exists():
        shutil.copy(get_package_data()['env_template'], '.env')
        click.echo("Created .env file - please edit with your API keys")
    
    # Copy example configs
    config_dir = Path('configs')
    config_dir.mkdir(exist_ok=True)
    
    for config in get_package_data()['run_configs'].glob('run_config_example_*.json'):
        shutil.copy(config, config_dir / config.name)
    
    click.echo("FLE workspace initialized!")
```

## Benefits

1. **Single command setup:** `fle init`
2. **No GitHub dependency** for basic usage
3. **Versioned configs** with package
4. **Docker automation** via CLI
5. **Clear separation** between package and user configs

## Migration Path

1. **Phase 1:** Include package data files
2. **Phase 2:** Add CLI commands  
3. **Phase 3:** Update docs to reflect new workflow
4. **Phase 4:** Deprecate manual setup instructions

This makes FLE truly "pip install and go" for end users.

***


### hackathon from the 11-12th

- finetuning speedrun

## presentations
- ~~cohere (kian)~~
- gpu mode (tbd)
