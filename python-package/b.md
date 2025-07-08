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