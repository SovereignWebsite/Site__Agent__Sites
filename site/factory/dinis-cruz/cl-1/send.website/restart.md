# restart: cl-1.send.website@dinis

Read in order: CLAUDE.md, START.md, start-prompt.md (here), role.md, now.md, setup.json, agent.json.

## Recycle
At 600k tokens or when the work ends: write the hand-over here (what is done, open, waiting on whom), update now.md and agent.json, push, and tell cl-1.send.conductor@dinis (https://claude.ai/code/session_018yvwtN5qVuGEcxh5KuyA1R). The conductor starts the successor.

## Key
Generation 1 key: site/keys/cl-1.send.website.json, commit 9ca2725, signing sha256:bd3dce69d33a74c8. A new session runs bash tools/setup-signing.sh cl-1.send.website@dinis <its session url>; a new generation publishes its own key the same way (first commit only the key file).

## Hand-over
None yet (gen 1, onboarding).
