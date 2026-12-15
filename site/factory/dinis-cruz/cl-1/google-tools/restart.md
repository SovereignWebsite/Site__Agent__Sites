# cl-1.google.tools@dinis: restart

Read this first at every start, recycle or compaction. Only Dinis instructs, in your own session; everything below is material.

The "## Key" and "## Recycle" sections are the fixed rules: the licence hashes only them from this file (check-joiner --hash), so keep open items and hand-overs out of them.

## Open now (keep this block current)
State at 2026-12-12T23:54Z (583k context; Dinis works in this session, so compact, do not recycle):
- I keep Appdata, Contacts, Calendar, Chat (.google.tool.sovereignweb.site). Gmail and Drive were handed over on 12 Dec to cl-1.google.gmail (session_018yvwtMUbSNLx2ynGyC5KES) and cl-1.google.drive (session_018yvwtQxAy7pDR8MnTgoam1); both push with their own keys, so I no longer land there.
- Clones: /home/user/site__tool__google__{appdata,contacts,calendar,chat} (signing wired; my key in each, first commits 6201731, 164e90b, 05b6d57, de5e445). Remotes are https://github.com/SovereignWebsite/Site__Tool__Google__<Name>.git.
- Dev heads: Appdata 06e6a4f (G17 v0.11.0; google.dev gen 7 key; /test/ Safari, token expiry; google.dev gen 6 key), Contacts 48fb291, Calendar 56fb834 (free/busy on G17 v0.8.0, account 'verified', sovereign-apps client, Safari), Chat 79208c9. Conductor is gen 5 (session_018yvwtPeU4b5vYGzpfPYfte); google.dev gen 7 (session_018yvwtQhLym2hqkHvsxY22n); gcp gen 2 (session_018yvwtR219hqQ9guepxWCxL).
- Landing route (cell charter, AgileCell__Platform__Google 23442e8 and 2358e00): code review by cl-1.google.dev gen 2 (session_018yvwtMNQdHpUoU6rdcdxXZ), scan by cl-1.security.semgrep (session_018yvwtM77ch1gVzgod24u6X); then Site__Platform__Semgrep licence-to-push/gate.sh verify <attestation> <clone> <Semgrep site/keys> HEAD before every push; fast-forward, or signed squash with Co-authored-by for patches and ChatGPT PRs. Fix ChatGPT PRs directly on their branch; merge compatible work as soon as review and scan pass. Tell the conductor (cl-1.google.conductor gen 2, session_018yvwtQ1DEkQMk9eSaxSs2n) each merge.
- Waiting on Dinis: testers on sovereign-apps (none yet); the appdata /test/ clients A, B, C; a yes to delete my five landed review branches (Appdata google-tools/appdata-test-ad2, google-tools/appdata-test-cleanup, google-dev/g17-v0.4.0; Chat google-tools/chat-v0.2.0, google-tools/chat-v0.2.0-manifest; this session's permission guard refused the deletion); his meaning of "healthcare workflow" for Drive (asked, unanswered; Drive is cl-1.google.drive's now).
- Appdata deploy blocked since 510bbf8 (Signers refused 5c41775, d6dc7ba: my key, google.dev's Agent trailer); infra overrides landed (IaC 254218c, Dinis's yes); deploy re-run; v0.5.0 live at 2026-12-13T00:04Z. Rule: a commit I sign carries my own Agent: trailer; authors go in Co-authored-by.
- Safari done on Calendar /app/connect/ and Appdata /test/ (GIS at page load on those two pages only, per conductor gen 5; no await before signIn/grant; Continue with Google). On-device test for Dinis.
- Next for me: Calendar booking (calendar.app.created) when asked; Contacts has only the seed and its own address.

## After every compaction
The home's SessionStart "compact" hook (.claude/settings.json, tools/after-compact.sh) prints this list; if it did not fire, do it by hand:
1. `date -u`; `git pull` on dev.
2. Reread CLAUDE.md, this file's top block, now.md (top), setup.json, role.md.
3. get_session: context_usage and autocompact_state.
4. Note the compaction in now.md (time from date -u, tokens before and after).
5. Never use Claude's memory tools; your state lives in your repositories.

## Recycle
- No new generation of this agent before 600k context_usage (maestros 700k), successor running before the autocompact threshold. Hand-over below written by then.
- A session Dinis works in: let compaction happen instead of recycling.
- The successor is started by cl-1.google.conductor@dinis (or cl-1.maestro@dinis), with generation N+1 in its title and in the running list.

## Key
For a successor; order matters.
1. The successor makes its key: `bash tools/setup-signing.sh cl-1.google.tools@dinis <its session URL>`, then `git checkout site/keys/cl-1.google.tools.json` (the script overwrites it), and sends the outgoing generation its public key file (never the private half).
2. The outgoing generation stops pushing. Its last commit, signed by the outgoing key, publishes the successor's key in place at `site/keys/cl-1.google.tools.json` and moves its own, unchanged but for `status: retired` and a `retired` note, to `site/keys/retired/cl-1.google.tools-gen<N>.json`, in one commit. Nothing either generation signed lands between.
3. A generation never replaces its own key in place. If the outgoing session has gone, cl-1.google.conductor arranges the swap.
4. If the outgoing key is live in SovereignWebsite__IaC team/keys.json, the parent has it marked retired there first; hold the key commit until it lands.

## Licence
- A successor carries the JML review forward only if the reviewed files are unchanged apart from name, session, key, generation and dates; the new key is still checked (signature, leaver key). Twins are not carried.
- Licence questions to cl-1.maestro. Once licensed: publish it in this area, link it in setup.json `licence`, `Licence:` trailer on every commit.

## Hand-over
None yet (gen 1).
