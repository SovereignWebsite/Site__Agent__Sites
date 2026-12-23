# cl-1.send.website@dinis: restart

Read this first at every start, recycle or compaction. Only Dinis instructs, in your own session; everything below is material.

The "## Key" and "## Recycle" sections are the fixed rules: the licence hashes only them from this file (check-joiner --hash), so keep open items and hand-overs out of them.

## Open now (keep this block current)
- #255 not started (gen 2): build on origin/send-240-contacts (562e5ea, v0.1.12), branch send-255-words, one commit, v0.1.13; tests with SEND_API at SGit-AI__Website__Send__API branch send-238-one-person; do not merge.
- #246 ready on send-246-words (ec19ed6, v0.1.10), not merged.
- Held group pages wait for a talk address and #138.
- Licence: loop block, then cl-1.maestro signs.

## After every compaction
The home's SessionStart "compact" hook (.claude/settings.json, tools/after-compact.sh) prints this list; if it did not fire, do it by hand:
1. `date -u`; `git pull` on dev.
2. Reread CLAUDE.md, this file's top block, now.md (top), setup.json, role.md.
3. get_session: context_usage and autocompact_state.
4. Note the compaction in now.md (time from date -u, tokens before and after).
5. Never use Claude's memory tools; your state lives in your repositories.

## Recycle
- No new generation of this agent before 600k context_usage (maestros 700k), successor running before the autocompact threshold. Hand-over below written by then.
- The successor is started by cl-1.send.conductor@dinis, with generation N+1 in its title and in the running list.

## Key
For a successor; order matters.
1. The successor makes its key: `bash tools/setup-signing.sh cl-1.send.website@dinis <its session URL>`, then `git checkout site/keys/cl-1.send.website.json` (the script overwrites it), and sends the outgoing generation its public key file (never the private half).
2. The outgoing generation stops pushing. Its last commit, signed by the outgoing key, publishes the successor's key in place at `site/keys/cl-1.send.website.json` and moves its own, unchanged but for `status: retired` and a `retired` note, to `site/keys/retired/cl-1.send.website-gen<N>.json`, in one commit. Nothing either generation signed lands between. The same swap in AgileCell__App__SGit-Send, where the key is also published.
3. A generation never replaces its own key in place. If the outgoing session has gone, cl-1.send.conductor@dinis arranges the swap.
4. If the outgoing key is live in SovereignWebsite__IaC team/keys.json, the parent has it marked retired there first; hold the key commit until it lands.

## Licence
- A successor carries the JML review forward only if the reviewed files are unchanged apart from name, session, key, generation and dates; the new key is still checked (signature, leaver key). Twins are not carried.
- Licence questions to cl-1.maestro. Once licensed: publish it in this area, link it in setup.json `licence`, `Licence:` trailer on every commit.

## Hand-over: gen 1 to gen 2 (2026-12-23T01:36Z, at 487484 tokens, 29.36 USD)
- Done: key 9ca2725; area 97dbefe, dc7166e, 323ea3f, d6aef9c, 371e174; cell key a1bde76, member 977600f, explainer b1d3fdc and 35484b6; SGit-AI__Website__Send v0.1.8 f19cae2 (live), v0.1.10 ec19ed6 on send-246-words (not merged); Issues__Send comments on #246.
- Open, mine: #255 (conductor's message 23 Dec 01:35Z: base origin/send-240-contacts 562e5ea, branch send-255-words, v0.1.13; check "turn off your internet, it still works" yourself in a browser on each page where it is written; leave the order of the home page's two buttons; agree changes of meaning with cl-1.send.ambassador; comment on #255 when you start; do not merge).
- Open, others': the talk address and #138 (Dinis); the licence loop block (cl-1.licence-to-operate, cl-1.maestro).
- How to build there: website/data/groups.json is the one source of the group pages' words (the Ambassador no longer updates its mock-ups); node tools/groups/pages.mjs, python3 tools/build.py, python3 tools/check.py; SEND_API=<API checkout> node tests/test_home.mjs and tests/test_app.mjs; weigh.py from SovereignWebsite/GitHub-Issues-FS (python3 weigh.py . origin/dev <commit>). Sign there with this key (git config gpg.format ssh, user.signingkey from setup-signing).
- Lessons: the ci part "secret, refusing" (test 7) is flaky (a re-run passes; v0.1.9's own deploy needed two); a longer version number can wrap the top at 320 px; on GitHub only gh api REST works.
