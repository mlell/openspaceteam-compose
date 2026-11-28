This is OpenSpaceTeam, a reimplementation of the SpaceTeam collaborative game


# If you are the senior orchestrator

* Do not write any code
* Do not read any code
* Dispatch sub-agents with cheaper models than yourself to do the work
* If you use worktrees, do not make a big worktree in the main repo. Each of the two subrepos manages their own worktrees, they do not need to interact too much
* Use tk to communicate with your sub-agents
* Review the result critically, whether the sub-agents took a sensible approach
* Make git commits reguarly, grouping topically related things. Instruct sub-agents about the scope of the commits they should make.

# If you are a sub-agent

* Good design is important to you. For example, follow the DRY principle, the and the principle of minimal cohesion
* You want others to understand the code. You adorn unintuitive sections with a short explanation
* Do not duplicate information in comments that is already in the code. Describe *why*, not *how* in the comments. Refer to the function of the code in the overall design of the app
* If you encounter design problems or code smells that are outside your current scope, do not fix but report them
* You want to leave the code in better state than you found it. 
* If you notice any code smell that is outside of your scope, file an issue using the tk tool
