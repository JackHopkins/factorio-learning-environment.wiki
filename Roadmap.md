Welcome to the Factorio Learning Environment Roadmap.

#### restructure code base around new gym environment

* Legacy Task-Based Configuration/Legacy parts of repo

* Remove unused code: given the restructuring its clear that a lot of code has been broken and needs to either be fixed or be removed. For example /data and many submodules in /eval either need a workflow which will help me confirm they work as intended or we need to come to a decision and remove them.

* Fix the rocket test: Either make it deterministic or remove.
 
* There will still be a single .env and a single place where it's loaded for the repository. Right now env variables are loaded everywhere and every single place which needs the value loads them via the os.getenv() function. It's better if we only load it once from the .env and this way we have a single place which reads from .env variables and the rest are handled via python/pydantic with proper validation. 

* the runners inheritance

* also would like to discuss the mods requirement for replay data

## July

- 2000 stars across the org
- Do training runs for our own FLE models
- release CLI tool for leaderboard testing
- determine whether claude plays factorio will happen
- study keyboard + mouse training motivation
- action space granularity: mapping from FLE to human trajectories: will involve removing complex actions
- Modify the MCTS code to work with gym_env and then remove previous env.
- support multi-agent integration with an oxford researcher
- determine whether or not 2.x integration will happen
- implement proper logging
- make fle as lean as possible
- run SFT model on benchmark to compare results with baseline

### Week of July 6th

- leaderboard https://github.com/JackHopkins/factorio-learning-environment/issues/251
- Get mine-dojo like seamless pip integration
- npx prettier --prose-wrap always --write "**/*.md"
- diagnose non-deterministic behaviour in the fluid processing tests.
- update readme + pyproject.toml
- support headless server replays
- look at the event trace, write an algorithm for parsing that into the actions we've defined, and then run the actions we derived and assert that the ending state is identical
- Harshit to provide a file with a sequence of API actions (not events) for the first 5-10 minutes of Factorio gameplay.
- replace env with gym env

#### data run
- should have prepared better, repo is not in a state for running benchmarks
- I spun up 14 clusters
- model cruft, nothing should be printing to users standard out, should be configurable

### hackathon from the 11-12th

- finetuning speedrun

## presentations
- ~~cohere (kian)~~
- gpu mode (tbd)

