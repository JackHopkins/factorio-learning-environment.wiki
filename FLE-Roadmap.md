Welcome to the Factorio Learning Environment Roadmap.

## June

### Week of June 29th
- implement proper logging
- Get mine-dojo like seamless pip integration
- publish fle to pypi.prg

#### restructure code base around new gym environment
* validate installation publish, build, etc.

* python package 

* data inside of fle

* leaderboard/docs

* max_assistant_length

* Legacy Task-Based Configuration

* Adopt Neel's structure with one tweak - move examples/ to top level ask harshit.

* Top level examples that are decoupled from fle - add examples/{agents/eval} for implementation examples not part of module install.

* Remove unused code: given the restructuring its clear that a lot of code has been broken and needs to either be fixed or be removed. For example /data and many submodules in /eval either need a workflow which will help me confirm they work as intended or we need to come to a decision and remove them.

* Fix the rocket test: Either make it deterministic or remove.

* fle/env/tools/agent/connect_entities/server.lua uncommented

* legacy everything

* It is recommended to keep the integrated GitHub Actions at their latest versions, updating them frequently.

## July

- Do training runs for our own FLE models
- release CLI tool for effortless leaderboard testing
- support multi-agent integration with an oxford researcher
- determine whether or not 2.x integration will happen

#### hackathon from the 11-12th

- finetuning speedrun

## presentations
- ~~cohere (kian)~~
- gpu mode (tbd)
