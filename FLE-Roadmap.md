Welcome to the Factorio Learning Environment Roadmap.

## June

### Week of June 29th
- implement proper logging
- Get mine-dojo like seamless pip integration
- publish fle to pypi.prg

#### restructure code base around new gym environment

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
- python package
* My assumption is that users will start a new project, import FLE, use env = gym.make("Lab") and then feed it some configuration, and use env.run() which would spin up the container (maybe pull down the image) and handle all of the complex handling. So the user wouldn't even need to know what was in the FLE codebase.
* this sounds good apart from our current config.json setup requiring FLE codebase knowledge, and the aforementioned .env files. Please discuss this at tonights meeting

***


### hackathon from the 11-12th

- finetuning speedrun

## presentations
- ~~cohere (kian)~~
- gpu mode (tbd)
