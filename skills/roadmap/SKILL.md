---
name: roadmap
description: Split a goal into several linked roadmap issues and start the independent ones in parallel. Creates one GitHub issue for each build-sized unit through the roadmap-mcp tools, links each issue to its dependencies with sub-issues, and marks ready the issues that have no open dependency. The build agent then runs each ready issue as its own pull request. Use when the user wants to plan several features at once, split a large goal, or types /roadmap.
---

# Roadmap

Turn one goal into a graph of build-sized issues. Start the issues that can run now. Leave the rest waiting on their dependencies.

The process is in `/Users/lean/work/portfolio/APPROACH.md`. The write tools are in `/Users/lean/work/roadmap-mcp`. The planner rules for claude.ai are in `PLANNER.md` next to this file. Keep both in step.

## Tools

Use only these MCP tools. They come from the `roadmap-mcp` connector.

- `list_repos`: the managed repos, with their cycle.
- `list_issues`, `get_issue`: read the roadmap. Use them to check for overlap with open work.
- `create_roadmap_issue`: create one issue shaped like `specs/TEMPLATE.md`. Pass `dependsOn` as issue numbers in the same repo.
- `set_priority`: set `priority:now` or `priority:normal`.
- `mark_ready`: clear an issue for the build agent. It refuses while any dependency is open, and it refuses a held issue.
- `hold`: block an issue with a reason.

If the connector is not available, stop. Tell the user the connector is missing. Do not write issues by hand.

## Steps

1. **Read the goal.** Find the project with `list_repos`. Use only repos with `cycle: agent`. If more than one repo fits, ask the user which one.

2. **Check the roadmap.** Run `list_issues` for the repo. Note any open issue that overlaps the goal. Tell the user about each overlap. Do not repeat it.

3. **Split the goal into a graph.**
   - Each node is one build cycle: one pull request that a reviewer can check. Keep each node small.
   - Write each node with a title, a summary, numbered requirements, and numbered acceptance criteria in Given/When/Then form. Use the same rules as `skills/spec/SKILL.md`.
   - Set `release` for libraries (`major`, `minor`, `patch`, or `none`). Set `release` to `none` for web apps.
   - Set `humanApproval` to `required` for auth, payments, legal text, or secrets.
   - An edge means "must merge first". Keep edges to the minimum. Two nodes that touch different files need no edge.
   - Do not write a node that only waits for another node with no work of its own. Merge it into a neighbor.

4. **Create the issues in dependency order.**
   - Create every node that has no dependency first. Then create the nodes that depend on them, passing `dependsOn` with the real issue numbers.
   - Set `priority` to `now` for the goal's first wave, and `normal` for the rest.
   - Do not call `mark_ready` yet.

5. **Show the graph.** Show one table in the chat:

   | # | Title | Depends on | Wave |
   |---|---|---|---|

   Wave 1 has no dependency. Each later wave depends only on earlier waves.

6. **Start the work only on request.**
   - If the user asked to build, call `mark_ready` on every issue in wave 1. Then call `mark_ready` on the other issues. Each call refuses while a dependency is open. Report each refusal as "waiting".
   - If the user asked only to plan, stop after step 5. Tell the user the next step is `/roadmap` with "build", or a "build" message to the planner.
   - Do not mark ready an issue that is held. Ask the user before you use `override`.

7. **Report.**
   - Give the issue numbers and links.
   - List the issues that started. Use the run links from `gh run list --workflow agent.yml` in the target repo.
   - List the issues that wait, and the open dependency for each.
   - Say which later waves still need `mark_ready` after their dependencies merge. The unblock step is not built yet. Until then, the user or the planner must call `mark_ready` for those.

## Rules

- Never merge a pull request. Never push to `main`.
- Never write a spec file in this skill. The issue body is the spec.
- Do not mark ready more than the user asked for. Starting a build costs API money.
- Write all text in ASD-STE100: short sentences, active voice, simple words.
