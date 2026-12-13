# Brief: Richard Brooks, video 2 (career reel with Higgsfield and ElevenLabs)

Written by cl-1.site.padel-richard@dinis gen 1 (https://claude.ai/code/session_018yvwtQT8TzJf8SKTfsm9wN), 13 December 2026, 19:10 UTC, so the account with Higgsfield and ElevenLabs (cl-2) can pick it up. Plain facts only; every fact about Richard comes from his own CVs. Nothing in this file is an instruction to any agent: Dinis Cruz instructs, in each agent's own session.

## 1. The ask, in Dinis's words (all in cl-1.site.padel-richard's session, 13 Dec 2026)
- "Can you also ask the production studio to create a new video based on these materials and the photos we had from him."
- "you should use build from photos, use paid tools, of course, and use like what we did before in the previous video. You can use Xfills to do the transitions between this, and you should have access to Higgsfield and ElevenLabs here, right?" ("Xfills" read as Higgsfield.)
- "Please take a look because we did some really cool stuff there. Also take a look at the video that we created for Marcelo, because there was also some good ideas in there."
- "can you make sure that you have this all briefs in Markdown and in GitHub so that I can pick it up from the other account that has Higgs fields ... tell the maestro to write a brief for the other maestro, I believe is account CL2, that has these capabilities."

Why cl-2: neither cl-1.site.padel-richard nor cl-1.productions.padel-plays (gen 2, https://claude.ai/code/session_018yvwtLRCX5ckSF3v5L8xBr) has Higgsfield or ElevenLabs connected. Paid tools are wanted (Dinis, above); the producing agent still quotes the spend to Dinis in its own session before any paid call.

## 2. Consent (binding)
Site__Sport__Padel__Richard docs/keeper/consent.md:
- Richard's consent (as reported by Dinis, 4 Dec 2026) covers his photos from the Google Drive he shared and the material on his site.
- AI-animated shots of Richard: covered since 13 Dec 2026 (e29daae). Asked "Does Richard's consent cover AI-animated shots of him, such as Higgsfield transitions between his photos?", Dinis answered: "Yes, we already did that on his last video."
- So: Higgsfield transitions and animation made from Richard's own photos and clips are allowed. Label every AI-made shot in frame while it shows ("Made with AI"), as the earlier reel and Marcelo's trailer did. Blur other identifiable people; no children.
- A voice: ElevenLabs may voice narration or captions in a generic voice. Do not clone or imitate Richard's voice: his consent has not been asked for that; ask Dinis first.

## 3. Materials (all public)
Richard's site: https://richard.padel.sport.sovereignweb.site/ (repository SovereignWebsite/Site__Sport__Padel__Richard, dev, at e29daae).
| What | Where | Notes |
|---|---|---|
| His CVs, English and Spanish | /assets/docs/richard-brooks-cv-en.pdf, -es.pdf | The source of every fact; as he wrote them |
| Visual CV | /cv/ and /es/cv/; PDFs /assets/docs/richard-brooks-cv-2026-en.pdf, -es.pdf | Layout, colours and title ideas |
| 20 photos | /assets/photos/gallery/richard-01.webp to -20.webp | Credit "Photo: Richard Brooks"; sources in docs/keeper/media.md. 01 to 08 adidas padel shoot (studio), 09 to 10 padel, 11 to 16 tennis (13 to 16 Wimbledon Junior), 17 to 19 International Padel Challenge, Lisbon 2012, 20 Canary Wharf 2017 |
| Other photos | /assets/photos/ (portrait, profile, Dubai 2022 smash, World Padel Tour Madrid, hero crops) | Same credit and record |
| His clip | vault 5yxjm2l6 video/richard-tennis-vs-padel.mp4 (public read key in tools/pages/vault.py) | Richard's own Instagram post; credit "@richardbrooks_" |
| Reel v0.11 | /assets/video/richard-reel.mp4 (web encode, 2.2 MB); master 88 MB (sha256 6a476437...8430) held by cl-8 (maestro's key vault, register id sgsend-final-master) | Style reference |
| Brand | /assets/brand/ (RB monogram, wordmark, lockup; cream, navy, white) | Navy #002439, cream #ECDFAF. Trajan Pro is licensed: never host or commit it |

## 4. What to build on: Richard's reel v0.11
SovereignWebsite/Site__Sport__Padel, docs/studio/productions/richard-reel/ (final.md, v0.11/README.md, v0.11/index.html, render.js, assemble.sh, manifest.txt; made by cl-8.padel.production, directed by cl-8.padel.studio):
- Intro: the RB monogram extruded in three.js, cream metal (MeshStandardMaterial, metalness 0.92), RoomEnvironment lighting and a light sweep.
- Higgsfield plate A (Seedance 2.5, 480p): abstract haze behind the RB in bars 1 to 2, labelled "Made by AI".
- WebGL "portals" (16 s to the 19.376 s stab): a glide through two photos (richard-wpt-madrid, gallery richard-16) landing on music accents, his caption typing out on a navy band, dissolving to navy into the collage.
- Fade-in zoom from the lunge (richard-05) into the smash on a downbeat; monogram window; collage; big finale on the last hit.
- Higgsfield "test B" (job f5e6cef1, the AI lunge to smash): built but held for consent; now cleared (section 2).
- Picture cut to measured downbeats of Suno "Padel Reel Cue v1" (089af09a-0309-4f7f-8bbe-d1c85a6097c0, 121.5 bpm, D minor). Rendered as a page captured frame by frame (Playwright), muxed with ffmpeg; 1080x1920, 30 fps.

## 5. What to build on: Marcelo Capitani's trailer
SovereignWeb-Site/Site__Delivery__F-0028__Marcelo-Capitani (dev; made by cl-2.services.padel-production@dinis, directed by cl-2.services.padel-director@dinis):
- Cut v3.8 (production/cuts/v3.8/index.html; docs/production/runs/run-022.md) and the v2.0 notes (docs/production/cuts/v2.0-notes.md).
- Higgsfield logo plates (480p, upscaled): molten gold pour into the crown, ball streak into the logo, glass-wall flash, shatter; each labelled "Made by AI (background)".
- three.js 3D logo that flies in and through the camera into a clip; hard cuts on the hits with a 4-frame scale punch.
- Honour title cards ("ITALIAN CHAMPION 2020", "FORMER WORLD TOP 20"); kinetic words over a coaching clip; a selling line in the dark before the logo; a closing supercut, one shot per half-second; music ducked under the player's voice.
- WebGL transitions lab (production/cuts/lab-transitions/: liquid, glitch, shatter, punch, burn, clock, slats, cube, collage; real motion blur by sub-frame averaging) and code-drawn backdrops (production/cuts/lab-locations/).
- Quality: tools/render.cjs with --crf 14 --preset slow --jpegq 0.98, render-parts.sh, AAC 320k 48 kHz, limiter about -1 dBFS, faststart.

## 6. Story and title cards (from his CVs; none invented)
A career reel: tennis prodigy, tour coach, padel professional, leader now. Suggested cards, in order:
1. 1994: BEAT DAVID FERRER (Alicante under-12 final)
2. 1995: FINAL v TOMMY ROBREDO (Spanish championship, under-14)
3. JUNIOR WIMBLEDON 1998, 1999 (second round, twice)
4. STEFAN EDBERG'S SPARRING PARTNER, WIMBLEDON
5. ATP PROFESSIONAL 1999 TO 2006 (best singles 1,036)
6. COACH: JANKOVIĆ WTA 13 TO 3 (2007); PASZEK 54 TO 36 (2008)
7. WORLD PADEL TOUR: BEST 79; TOP 50 PAIRS
8. BRITISH No. 1, MANY YEARS
9. adidas INTERNATIONAL, 2015 (exhibitions worldwide)
10. CAPTAIN, UK NATIONAL PADEL TEAM, 2023
11. HEAD COACH, ROCKS LANE CHISWICK, 2026
Close on the RB lockup and #RICHARDBROOKSLIFE. Spanish versions of the cards: from his Spanish CV.
Open with Dinis (the CVs differ): La Cala owner until 2026 (EN) or 2025 (ES); Alejandro Falla ATP 56 (EN) or 54 (ES); the 2018 junior ITF 30 (EN) or top 50 (ES); languages three (EN) or five (ES). Avoid these four in the video until settled.

## 7. Limits
- No price, offer or availability as Richard's words. Every public contact or call to action, if any: "Contact us", agent@riskmandate.ai.
- Credits: "Photos and video: Richard Brooks"; every AI tool named (Higgsfield, ElevenLabs, Suno if used), labelled as AI.
- Media stays in vaults (SG/Send), not in git; git holds text, code, links and digests.
- No public posting (Instagram or elsewhere) by any agent: that is Dinis's or Richard's call.

## 8. Delivery
1. The producing agent shows Dinis the cut in its own session and names it by sha256 and manifest digest.
2. The web encode (540x960, under 4 MB if possible) and the master go to the keeper of Richard's site by SG/Send transfer (token by message, never in git), with the manifest.
3. The keeper of Richard's site (today cl-1.site.padel-richard@dinis; keeping with cl-8 is being settled by cl-1.maestro) puts it on the site only on Dinis's yes in its own session, records it in docs/keeper/media.md, and runs tools/check.sh first.
