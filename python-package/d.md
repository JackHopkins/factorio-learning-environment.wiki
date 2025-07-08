## CLI vs Python Integration Strategy

### **Current State Analysis**

**CLI currently requires:**
- Git clone (for config files)
- Manual .env setup
- Docker container management
- Complex run config JSONs

**Python integration is:**
- Simple: `from fle.env import FactorioInstance`
- Direct: Immediate access to tools
- Self-contained: No external files needed

### **Recommended Approach: Unified Interface**

**Make CLI and Python use the same underlying system:**

```python
# fle/core.py - Shared core functionality
class FLECore:
    def __init__(self, config: Optional[FLEConfig] = None):
        self.config = config or FLEConfig.from_env_file()
        self._validate_setup()
    
    def _validate_setup(self):
        """Check Docker, .env, etc."""
        missing = self.config.validate_for_experiment()
        if missing:
            raise FLESetupError(f"Missing: {', '.join(missing)}")
    
    def create_instance(self, **kwargs) -> FactorioInstance:
        """Create FactorioInstance with validation"""
        return FactorioInstance(**kwargs)
    
    def run_experiment(self, run_config: Union[str, dict]):
        """Run experiment from config file or dict"""
        # Shared logic for both CLI and Python
        pass
```

### **CLI Should NOT Require Git Clone**

**Solution: Package everything needed**

```toml
# pyproject.toml
[tool.hatch.build.targets.wheel]
packages = ["fle"]
include = [
    "fle/configs/*.json",  # Example run configs
    "fle/templates/.env.example",
    "fle/cluster/local/run-envs.sh",
]
```

**CLI commands:**
```bash
# Install from PyPI
uv add factorio-learning-environment

# Initialize workspace (copies configs, creates .env)
fle init

# Setup Docker containers
fle docker-setup

# Run experiment
fle run --config=open_play
```

### **Python Integration Stays Simple**

```python
# Direct usage (no setup needed)
from fle.env import FactorioInstance
from fle.commons.cluster_ips import get_local_container_ips

ips, udp_ports, tcp_ports = get_local_container_ips()
instance = FactorioInstance(address="localhost", tcp_port=tcp_ports[-1])

# Or use the unified interface
from fle.core import FLECore

fle = FLECore()  # Auto-loads .env, validates setup
instance = fle.create_instance(address="localhost", tcp_port=tcp_ports[-1])
```

### **Key Principles**

1. **CLI and Python share the same core** (`FLECore`)
2. **CLI provides convenience** (setup, config management)
3. **Python provides direct access** (for developers/researchers)
4. **No git clone required** for either approach
5. **Same validation logic** for both interfaces

### **File Structure**

```
fle/
├── __init__.py
├── core.py          # Shared core functionality
├── cli.py           # CLI commands
├── config.py        # Pydantic config models
├── configs/         # Packaged example configs
│   ├── open_play.json
│   └── lab_tasks.json
├── templates/       # Packaged templates
│   └── .env.example
└── env/
    └── instance.py  # Existing FactorioInstance
```

### **Migration Path**

1. **Phase 1:** Create `FLECore` class
2. **Phase 2:** Package config files and templates
3. **Phase 3:** Add CLI commands (`fle init`, `fle run`)
4. **Phase 4:** Update docs to show both approaches

### **Benefits**

- ✅ **No git clone needed** for CLI
- ✅ **Same validation** for both interfaces
- ✅ **Python stays simple** for direct usage
- ✅ **CLI provides convenience** for experiments
- ✅ **Shared codebase** reduces maintenance

**Bottom line:** CLI should be a convenience layer over the same Python API, with everything packaged so git clone isn't needed.