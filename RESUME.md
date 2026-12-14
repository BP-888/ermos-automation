# Resume notes

Temporary. Delete each section once it is picked up; delete the file when none remain.

# Collateral for Flyers (paused 16 Nov 2026; resume Fri 20 Nov, 11am Sydney)

Session: "Collateral for Flyers". Presentations get their own later session, "Collateral for Presentations". Video is last and parked.

## Agreed with Brad (16 Nov)
- Look and feel: the Outbound Collateral Style Guide v2.1 is correct for all outbound collateral.
- Images: Brad generates in Ideogram or licenses stock from 123RF; Claude turns them into the finished piece. No generator makes the finished branded asset.
- Copy: every piece goes through the shared marketing-copy skill, No AI Slop and the Hormozi Standard. Quality bar: high impact, punchy, interesting.
- Facts and audience for outbound collateral: the selected ICP page first (proposed: the Claims Register still blocks unsupported product claims).
- Order: LinkedIn (being built now) -> Facebook and Instagram organic posts -> video. No paid ads.
- marketing-copy becomes the one copy step every channel calls; its rules live only there.

## Since then
- 16 Nov: board rule added to marketing-flyers s3: every flyer uses "Resident AI" at least once.
- 17 Nov: resume deferred by Brad (busy day); nothing decided.
- 20 Nov: map of the flyer process published (numbered groups, Brad's convention): https://claude.ai/artifact/51MR7b5C2tXjhMdbuqEhZy. "Map this workflow" proposed as a reusable skill; waiting on Brad's yes.

## Done
- HQ Proposed Change: "B2B sounding board for marketing-copy review" (Hormozi lead; Dunford, Ehrenberg-Bass/B2B Institute, Wiebe, Walker): https://app.notion.com/p/41a77626a809819eb2adccc6daa690e2. Waiting on Brad.
- B2B best-practice research for Australian AI/IT (in chat, 16 Nov): win before the first call, lead with trust and assurance, show you understand the specific problem, build memory for the 95%, sell practical outcomes, arm the champion, no AI washing.

## HQ edits listed for Brad (not made; Brad said he would make them)
1. marketing-copy s1: add "high impact, punchy and interesting"; read the ICP page first for outbound collateral.
2. Outbound Collateral Style Guide s7: name Ideogram and 123RF; copy the stock licence rule from marketing-linkedin-posts.
3. Decisions Log: LinkedIn -> Facebook/Instagram organic -> video.
4. Business Brain (HAU) 05 Tools: paid Meta ads line conflicts; correct or mark Superseded.
5. marketing-flyers: step 2 names the ICP page; step 6 adds 123RF; s9 item 4 (style guide still Draft) is stale.

## Flyer process today (marketing-flyers V4)
11 steps, two gates: concept -> ground brief -> brief -> copy and review (marketing-copy) -> Gate 1 copy -> image (Ideogram by hand) -> build from master HTML -> export check -> review -> Gate 2 -> file and register.

## Tomorrow: what Claude needs from Brad to draw the flyer process flow
1. DONE 20 Nov: Brad approved the B2B sounding board. Now in marketing-copy s4 (V3.2); Proposed Change marked Applied; Decisions Log entry added.
2. The five HQ edits above: has Brad made them, or should Claude?
3. Format and home for the flow: a visual diagram on the marketing-flyers page (recommended) or a Miro board.
4. Who generates Ideogram images and buys 123RF licences (Brad assumed), and where licence records go.
5. One real flyer to walk through end to end (candidates: Barristers V3 finish, or the first Aged Care brief).
6. Access to ~/ERMOS Files on Brad's Mac (connect the folder, or upload the master source, Dominion render and images).

## Still open (no action until LinkedIn ships)
- No Facebook Page; Metricool has no social account connected (checked 16 Nov).
- marketing-copy-gate not built; marketing-copy skill not validated.
- Wispr Flow has no meetings recorded since August (voice-of-customer source).

# LinkedIn via Buffer (17 Nov 2026)

- Buffer replaces Metricool. Buffer connector in Claude plus API key (network secret, api.buffer.com) both tested. Org "My organization" 6afb9d9818b2c23d2019163c; channels Brad Pickett profile 6afba076ece6dfde5feecb2b, ERMOS page 6afba076ece6dfde5feecb2c. Free plan: 3 channels, 10 scheduled posts.
- Rulings today (Decisions Log): posting time = Buffer's recommended slot; Buffer posts from Brad's profile, Brad reposts as ERMOS; published files carry no version names (clean_file.py); every post has an approved first comment, peer-sharing, never fear-driven or lecturing.
- SOP marketing-linkedin-posts V18 step 7 holds the working Buffer procedure. Known fault: Buffer can reset Document Title to an upload code; re-check before Schedule Post.
- Post 2 scheduled: Buffer 6afbaa0662442978ea2de174, Wed 18 Nov 2:10pm; repost reminder 2:20pm (scheduled task). Leftover draft 6afba33b797935b975cfa6b6: delete on Brad's yes.
- Concept Bank (HQ, 30 concepts, six industries) loaded as Draft; Post 3 (Gen Z financial advice) parked by Brad.
- Coles cyber incident post (approved version B, first comment 2): separate Buffer draft 6afbdc3d4b26315855c05c4c, Thu 19 Nov 3:42pm. Brad attaches "When big companies have cyber incidents, what protects your practice.pdf" and schedules. Facts re-check reminder 9am Thu (trig_01BMDKYSy5fHBQ3YEy7uZRuh).
- Pre-delivery gate (17 Nov 2026): skills/marketing-copy-gate/scripts/post_gate.py runs the nine-item checklist per post folder (marketing/linkedin/posts/<post>/post.json); post_gate_hook.py in .claude/settings.json blocks Buffer and file sends unless PASS (PREVIEW waiver = view only). review_page.py builds the approval page; rf123_search.js searches 123RF and reads Stock Photo / editorial labels. SOP marketing-linkedin-posts V25.
- Posts: post-2 PASS (scheduled Wed 18 Nov 2:10pm). coles-cyber-incident PASS (unnamed supermarket version, review page https://claude.ai/artifact/9UnmSNiukBZMc4CfWAGdvv). ai-threat-carousel PREVIEW: needs first comment pick + partners' sign-off (partners page https://claude.ai/artifact/B1HdjEzUtFcSBvCFk99hoe). Resume with Brad Wed 18 Nov 9:30am (scheduled reminder).
- Gap: Buffer takes documents only from a public permanent URL, so Brad attaches carousel PDFs by hand until carousels have a public home (proposed: a downloads folder on ermos.com.au, needs Will).

# Agentic Agent System (paused 20 Oct 2026, 7:45pm Sydney)

## Where we are
- **Reply Desk (tasks 1.7, 1.8): LIVE since 20 Oct 2026, 7:40pm.** n8n `revenue-reply-desk` (78doWUk0vqhytWHO) is published. Smartlead sends replies to it through campaign webhooks 927340 (campaign 4122423, TEST_CopyA) and 927339 (campaign 4042388, Accounting Q4); read back and confirmed. Pattern: routing. Lanes: routine interested or meeting reply sends after 4 business hours unless Brad taps Don't send; other drafts need his tap (48 hour expiry); pricing, security, complaints and instructions get no draft; out of office and unsubscribe are logged only.
- **Smartlead launch standard v2 approved 17 Nov 2026** (outreach-campaign-launch-standard): message gate, 200-lead pilot with stop rule (<2 interested = stop), tracking off, sending limits, any "no" = remove, daily key check. Generic launch workflow and guard/Reply Desk/report fixes being built in n8n; all Smartlead work stays unpublished until a fresh key is in n8n.
- **Smartlead PAUSED 17 Nov 2026 (Brad):** every campaign paused by hand; cold sending was not working. Decisions Log entry "Smartlead sending paused: all campaigns". Seed test dropped. Reply Desk stays on for replies to emails already sent. Simran Kalra (SCBA) unsubscribed and blocked by hand. No n8n workflow adds leads to Smartlead; `smartlead-reply-router` was already off. Still on and reading Smartlead: `outreach-campaign-guard` (daily, never resumes a campaign) and `revenue-weekly-report` (Friday, needs Brad's approval before sending).
- **Proven 21 Oct 11:23am:** a real lead's out-of-office reply (campaign 4122423) reached Reply Desk through the campaign webhook (execution 174) and was logged. Campaign webhooks work; no router forward needed. The drafting lane is still unproven on a real reply.
- **One map: Everything I Do** (https://claude.ai/artifact/961JzTme1pCUR1mJrCjLgc), Brad 17 Nov 2026. Reads HQ live. New "Is it working?" panel (files/lights.js) shows Built / Running / Getting results per capability; results come from the new Capabilities fields Success measure, Target, Latest result, Result light, Measure status (all Draft until Brad approves each). Ermos Operating Map and Business Control Map retired (Operating Map URL now a pointer page; Business Control Map daily rebuild task switched off, page marked Superseded).
- **Meeting Actions (9.4, 5.3, 8.5): LIVE since 20 Oct 2026.** n8n `hq-meeting-actions` (uKIfMi5y4Ah25K9k), weekdays 6:30am Sydney. Notion access and Wispr Flow login confirmed by a real run (0 meetings in Wispr Flow on 20 Oct). Pattern: prompt chaining. Drafts only; Brad sends.
- **HQ updated 20 Oct (write over):** Hormozi Standard v2.1, hq-approval-gate v0.3 (silent expiry), Everything I Do 1.7 and 1.8, Decisions Log entry.
- **Lead List:** stays in the n8n pod; needs n8n setup items and rulings from Brad.

- **Repo tidy (21 Oct):** `main` created from this branch plus the scraper wave runner (`claude/brave-darwin-ohugkg`). Tests pass on `main`. GitHub refused `archive/*` tags from the session, and the session may not delete branches, so Brad does those in GitHub. Brad still to: (1) set `main` as the default branch, (2) rename the repo to `ermos-automation`, (3) delete branches `claude/brave-darwin-ohugkg`, `claude/beautiful-cori-2ncjud`, `claude/zen-hawking-isjmkj` (all fully inside `main`). Branches `claude/agent-reply-desk`, `claude/agent-meeting-actions` and `claude/agent-lead-list` hold superseded agent designs (replaced by the n8n builds; the HQ architecture page holds the decision). They are the only copy, so delete them only on Brad's word.

## What I need from Brad
1. **The 3-Minute AI Exposure Check link** for the Hormozi Standard section 3. Until then every "yes please" reply goes to Brad to answer himself.
2. **Notion test row** "TEST row from n8n (delete me)" in Meeting Actions: delete it.
3. **Smartlead API key:** only if Brad restarts sending. Smartlead rejected Reply Desk's key on 16 Nov, so its unsubscribe and block steps fail.

## Morning Brief (after the two workflows are live)
API key and `ant`: blocked 20 Oct. ANTHROPIC_API_KEY is not visible in the cloud session, and the session's safety screen blocked downloading `ant`. To unblock: add the key under the environment's settings (Network secrets or environment variables, named ANTHROPIC_API_KEY), start a new session, and allow the `ant` download. Then: confirm the key, install `ant` 1.42.0, show the dry-run plan, apply only on Brad's go, run one test brief with `python managed-agents/brief.py run`.

## Remember at go-live
Switch off the claude.ai scheduled task that runs today's morning brief, the same day the Morning Brief agent goes live.
