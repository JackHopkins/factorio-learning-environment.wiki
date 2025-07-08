Welcome to the Factorio Learning Environment Roadmap.

#### restructure code base around new gym environment

* requirements.txt files

* data moved to root

* max_assistant_length superfluous

* Legacy Task-Based Configuration/Legacy parts of repo

* Adopt Neel's structure with one tweak - move examples/ to top level ask harshit.

* Top level examples that are decoupled from fle - add examples/{agents/eval} for implementation examples not part of module install.

* Remove unused code: given the restructuring its clear that a lot of code has been broken and needs to either be fixed or be removed. For example /data and many submodules in /eval either need a workflow which will help me confirm they work as intended or we need to come to a decision and remove them.

* Fix the rocket test: Either make it deterministic or remove.

* fle/env/tools/agent/connect_entities/server.lua uncommented and incorrectly ordered functions

## July

- 2000 stars across the org
- Do training runs for our own FLE models
- release CLI tool for leaderboard testing
- determine whether claude plays factorio will happen
- update readme + pyproject.toml
- study keyboard + mouse training motivation

### Week of July 6th

- support multi-agent integration with an oxford researcher
- determine whether or not 2.x integration will happen
- nightly builds https://github.com/JackHopkins/factorio-learning-environment/issues/252
- cli wrapper entry point https://github.com/JackHopkins/factorio-learning-environment/issues/248
- leaderboard https://github.com/JackHopkins/factorio-learning-environment/issues/251
- implement proper logging
- Get mine-dojo like seamless pip integration
- publish fle to pypi.prg
- prettier rendering
- diagnose non-deterministic behaviour in the fluid processing tests.
- uv + pip dual support
- Modify the MCTS code to work with the new structure.

### hackathon from the 11-12th

- finetuning speedrun

## presentations
- ~~cohere (kian)~~
- gpu mode (tbd)