Welcome to the Factorio Learning Environment Roadmap.

#### restructure code base around new gym environment

* Legacy Task-Based Configuration/Legacy parts of repo

* Remove unused code: given the restructuring its clear that a lot of code has been broken and needs to either be fixed or be removed. For example /data and many submodules in /eval either need a workflow which will help me confirm they work as intended or we need to come to a decision and remove them.

* Fix the rocket test: Either make it deterministic or remove.
 
* There will still be a single .env and a single place where it's loaded for the repository. Right now env variables are loaded everywhere and every single place which needs the value loads them via the os.getenv() function. It's better if we only load it once from the .env and this way we have a single place which reads from .env variables and the rest are handled via python/pydantic with proper validation. i.e. have a single source of truth config file (details in the post repo restructure enhancements issue)

* the runners inheritance

## July

- 2000 stars across the org
- Do training runs for our own FLE models
- support multi-agent integration with an oxford researcher
- determine whether or not 2.x integration will happen
- implement proper logging
- make fle as lean as possible
- run SFT model on benchmark to compare results with baseline

### Week of July 27th

- [leaderboard](https://github.com/JackHopkins/factorio-learning-environment/issues/251)
- npx prettier --prose-wrap always --write "**/*.md"
- update readme + pyproject.toml
- v0.3.0
    - everyone add their name to pyproject.toml
    - benchmarking results to leaderboard
    - update readme properly
    - release webpage

## Unknown
- diagnose non-deterministic behaviour in the fluid processing tests.
- determine whether claude plays factorio will happen
- study keyboard + mouse training motivation
- Modify the MCTS code to work with gym_env and then remove previous env
- action space granularity:
    - mapping from FLE to human trajectories: will involve removing complex actions
    - look at the event trace, write an algorithm for parsing that into the actions we've defined, and then run the actions we derived and assert that the ending state is identical
    - Harshit to provide a file with a sequence of API actions (not events) for the first 5-10 minutes of Factorio gameplay.