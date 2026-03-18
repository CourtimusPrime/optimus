Optimus is a codebase optimization script designed to run weekly overnight. 

In a single script, it runs:

- Claude: `/application-performance:performance-optimization --focus balanced --depth comprehensive`
- Bash: `mkdir tasks && mv *_OPTIMIZATION_PLAN.md tasks`
- Claude: `/prd @tasks` (in pairs/threes of prd docs of similar domains, then creating prds of those files, then those, until you have a single prd markdown file containing the optimization implementations)
	- Ideally, create `tasks/bracket-1` then `tasks/bracket-2` and so on until the final bracket is made called `prd-final`
	- E.g. 10 > 5 > 3 > 2 > 1, or 9 > 3 > 1
- Claude: /ralph on that final prd file, converts it into ralph/prd.json
- Run `ralph-fix.sh`: Runs regular Ralph but on completion, runs `claude --dangerously-skip-permissions "1. Run /simplify, 2. Create a PR with main, 3. Run /security-review and resolve issues that appear, 4. Run /review and resolve issues that appear, 5. Commit all unstaged changes and fetch remote."`

> Above is my current plan because I was originally frankensteining the whole thing. Now, I want to turn it into a thin .sh file that can execute all of this in one run. 

When it finishes after an hour or so, you have a ready-to-merge branch that has significantly improved the performance and security of your codebase. So when you wake up in the morning, your codebase is stronger than it was before and you didn't have to lift a finger.