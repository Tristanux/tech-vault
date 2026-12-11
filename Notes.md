Let's clarify what I want.

When using a coding agent, a big part of the model's workload is traversing the project with basic tool calls (ls, grep, glob, read) to identify the relevant code/config to handle. This costs lots of tokens, scaling with the codebase size.
But this simple work does not require a powerful and costly model, it can be done very  efficiently by a small specialized model, running locally using an average GPU. It's a waste of resources to have this menial work done by a frontier model.

So here is what I'd like to set up:
- Whenever the main model coding agent needs to find elements in the project, it automatically delegates tasks to a specialized subagent running on a local model
- This includes finding files, configs, code blocks (functions, classes etc.), modules, resolve dependencies (by following imports) etc.
- This should be transparent and automatic, without leaving traces in the project repo. Maybe direct output subagent -> main agent ? Using a tmp folder in .gitignore ?

Let's try to find a robust solution.