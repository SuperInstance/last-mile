# BRIEF: survey Casey's own related projects (SuperInstance on GitHub) for what last-mile's sandbox can learn from or reuse

Casey has many related projects on GitHub under SuperInstance: games, MUDs, agent harnesses, simulators, TTRPG engines. last-mile is heading toward **the sandbox**: a paintball city-tactics match in Otherhere that kids change by talking to an AI co-developer (docs/design/sandbox-on-otherhere.md; read it first, plus README.md and docs/design/decisions.md D1-D76). Find what these repos already solved that the sandbox needs.

## The repos
- The **erised** family: erised, erised-exocortex, erised-cli, erised-mirror, mavis-erised, erised-sequencer, erised-fleet-table, cf-deployments, qthe (found with `gh api "search/repositories?q=erised+user:SuperInstance"`; include any others that search returns).
- dmlog-ai-1, DMLogn8n, ec2mud, mud-mcp, mudra-vessel-bridge-pkg, quilt-vm-typescript, git-native-mud, mud-arena, mud-engine, plato-puppeteer, lau-a2ui, room-topology, MuOxi, plato-ml, mud-expert-1, holodeck-core, SuperInstance-gamedev, training-data-collector, holodeck-cuda-1 (all under github.com/SuperInstance).

## How
**Read only, through the GitHub API** (`gh api repos/SuperInstance/<name>`, `.../contents/<path>`, `.../commits`, `.../languages`). Don't clone and don't run any of their code. For each repo: the README, the main source layout, the key files, the last commit date, and the license.

## Deliver: docs/research/superinstance-survey.md
1. **One table**: repo | what it is (one line) | language | size or maturity (last commit, commit count, tests?) | license | relevance to the sandbox (high / medium / low).
2. **For each high and medium repo**, a short section:
   - what it solved;
   - the specific ideas, formats or mechanisms the sandbox could use, mapped onto the sandbox doc's sections: the starting match, the Vibe Dictionary, the co-developer Bench and rival Bolt, the Glitch Meter, Otherhere as stage, kids' safety, the smallest slice;
   - whether to reuse the code, port the idea, or just learn from it;
   - any conflict with last-mile's rules (determinism/bit-exact replay D69, "only decisions travel", never wait, data not code).

   Quote file paths for every claim.
3. **Cross-cutting patterns:** what recurs across the projects. Examples to look for: rooms/topology as the world model (MUDs), a DM or narrator agent, a rewindable sha256 ledger and dice (erised-sequencer: compare with last-mile's hash-chained log), A2UI live UI, training-data capture, holodeck sims. Which deserve to become shared infrastructure?
4. **The top 5 things to bring into the sandbox, ranked**, each with the smallest first step.
5. **Also list what was surprising or seems stale** (archived, broken, superseded by another repo).

Don't edit any other file. Do not commit. Answer in English, with the table and the top 5 in your final message.

## CONTINUE (handover: the previous agent on this job stopped when its provider's quota ran out; its uncommitted work is in this worktree)
You are taking over this job. Run `git status` and `git diff` to see what the previous agent already did, and read any notes or drafts it left. Then finish the brief from there: keep what is sound, fix what isn't, and don't redo finished steps. Report what you inherited and what you did.

## CONTINUE (handover: the previous agent on this job stopped when its provider's quota ran out; its uncommitted work is in this worktree)
You are taking over this job. Run `git status` and `git diff` to see what the previous agent already did, and read any notes or drafts it left. Then finish the brief from there: keep what is sound, fix what isn't, and don't redo finished steps. Report what you inherited and what you did.

## NOTE from the reviewer (after your last run)
Your last run started five sub-agents for the deep dives, then exited before they reported, so only the skeleton (49 lines) is on disk. **This time, don't spawn sub-agents or background agents.** Do the reading yourself, repo group by repo group, and write each group's sections into docs/research/superinstance-survey.md as you finish it, so progress is saved even if the run stops. Finish with the table, cross-cutting patterns, the top 5 and the stale list.

## CONTINUE (handover: the previous agent on this job stopped when its provider's quota ran out; its uncommitted work is in this worktree)
You are taking over this job. Run `git status` and `git diff` to see what the previous agent already did, and read any notes or drafts it left. Then finish the brief from there: keep what is sound, fix what isn't, and don't redo finished steps. Report what you inherited and what you did.

## CONTINUE (handover: the previous agent on this job stopped when its provider's quota ran out; its uncommitted work is in this worktree)
You are taking over this job. Run `git status` and `git diff` to see what the previous agent already did, and read any notes or drafts it left. Then finish the brief from there: keep what is sound, fix what isn't, and don't redo finished steps. Report what you inherited and what you did.

## CONTINUE (handover: the previous agent on this job stopped when its provider's quota ran out; its uncommitted work is in this worktree)
You are taking over this job. Run `git status` and `git diff` to see what the previous agent already did, and read any notes or drafts it left. Then finish the brief from there: keep what is sound, fix what isn't, and don't redo finished steps. Report what you inherited and what you did.
