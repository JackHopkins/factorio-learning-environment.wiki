```python
# fle/config.py
from pydantic import BaseModel, Field, validator
from typing import Optional, List
from pathlib import Path

class FLEConfig(BaseModel):
    # Database
    db_type: str = Field(default="sqlite", description="Database type: sqlite or postgres")
    sqlite_db_file: Optional[str] = Field(default=".fle/data.db")
    
    # API Keys (optional for basic usage)
    openai_api_key: Optional[str] = None
    anthropic_api_key: Optional[str] = None
    
    # Docker/Cluster
    cluster_name: Optional[str] = None
    
    @validator('db_type')
    def validate_db_type(cls, v):
        if v not in ['sqlite', 'postgres']:
            raise ValueError('db_type must be "sqlite" or "postgres"')
        return v
    
    @classmethod
    def from_env_file(cls, env_path: str = ".env"):
        """Load config from .env file"""
        from dotenv import load_dotenv
        import os
        
        load_dotenv(env_path)
        
        return cls(
            db_type=os.getenv("FLE_DB_TYPE", "sqlite"),
            sqlite_db_file=os.getenv("SQLITE_DB_FILE", ".fle/data.db"),
            openai_api_key=os.getenv("OPENAI_API_KEY"),
            anthropic_api_key=os.getenv("ANTHROPIC_API_KEY"),
            cluster_name=os.getenv("CLUSTER_NAME"),
        )
    
    def validate_for_experiment(self) -> List[str]:
        """Return list of missing required fields for experiments"""
        missing = []
        
        # For experiments, you need at least one API key
        if not self.openai_api_key and not self.anthropic_api_key:
            missing.append("At least one API key (OPENAI_API_KEY or ANTHROPIC_API_KEY)")
        
        return missing
```