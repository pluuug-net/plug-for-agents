---
name: plug
description: >
  Work with Plug's MCP tools: read a paid-social account's action recommendations (Moves),
  creative approach performance, winning and losing creatives and elements, creative briefs,
  the brand (profile and kit) and the documents Plug has published for the customer (Pulse, competitor
  reports). Use when the user asks what to do on their ad account or how their creatives
  perform. To make creatives from Plug's briefs, use the make-creatives skill.
---

# Working with Plug

Plug is an AI performance marketer for paid social. Its MCP tools return conclusions, not raw
metrics: what to do next (Moves), how the account did on each campaign's own goal, which creative approaches and elements win or lose and why,
what to make next (creative briefs), the brand rules production must follow (brand profile and kit), and
the documents Plug has published for this customer (Pulse, competitor reports).
Everything is scoped to the workspaces the user's Plug account can access, and everything is
read-only except the brand tools (rule 2a). Only five tools reach an ad account, and each asks the user first:
`plug_update_move_ads` pauses ads or turns back on the ones Plug paused, `plug_update_move` changes a budget, goal or value rule Move's value,
`plug_create_ads` creates ads from finished briefs, `plug_update_ad_launch` retries a launch, edits launched ads, or turns an ad linked to a brief on or off,
and `plug_update_agent` turns on or runs an agent that acts on Moves by itself.

## Operating rules

1. **Start with `plug_overview`** (or `plug_whoami`) to get the advertiser ids you may read.
2. **Plug changes an ad account only through five tools, after the user agrees.** `plug_update_move_ads`
   pauses a Pause Move's ads (or, with `turn_back_on`, turns back on the ones Plug paused, until the next Moves run),
   `plug_update_move` with `value`, `percents` or `put_back` changes a budget, cost per result goal or
   value rule Move's value, `plug_create_ads` creates ads from finished briefs, `plug_update_ad_launch`
   retries a launch, edits launched ads, or turns an ad linked to a brief on or off, and `plug_update_agent`
   turns on or runs an agent, which then acts on Moves within its own limits without asking again. The user sees
   exactly what will happen first. Nothing else here creates, pauses or edits a campaign, ad set or ad. Never claim
   an action was taken on Meta unless one of those five tools returned it, or an agent's run says so.
2a. **The brand tools write to Plug.** `plug_update_brand`, `plug_create_brand_images`,
   `plug_update_brand_image` and `plug_delete_brand_image` change the settings Plug's own creative
   work is generated from, and the client asks the user before each one runs. Before an update,
   read the current values with `plug_get_brand` and tell the user what will change; after it,
   report the before/after the tool returns.
3. **Quote the population next to every figure.** The approaches, media and tags tools all
   return one `population` block (scope, window, event, filters, comparison group, benchmark)
   and its one-line `description`; every row carries the same line as `measured_on`. Say it
   next to the numbers. A number without its population is a wrong answer waiting to happen.
   The three tools share one rulebook, read from the Creatives page itself: the ad account is
   the dominant one unless you name it, the window is the last 30 days unless you set it,
   active and paused creatives both count unless you turn `active_only` on, and a CPA is always
   one named event. Every verdict is made inside a comparison group (funnel | event | audience |
   format) against that group's typical ad, and the default answer covers every group. Name one
   in `comparison_group` (media and elements) to read that group alone, with its typical ad
   (`benchmark.median`) and average (`benchmark.mean`). Compare figures within a group only,
   never across.
4. **Never blend events or budgets.** `kpi_spend` is non-blended (only media optimising for the
   named event); `totals.spend_all_events` is blended. Present each as itself. Conversion counts
   for different events are never added together.
5. **Use the page's own verdict words** (Winner / Test / Loser / Unclear / Mixed / No verdict),
   never the colour codes.
6. **The CSV exports are files, not answers.** `plug_export_creative_tags` (raw tags) and
   `plug_export_creative_performance` (daily performance per creative) return a single-use
   download link (valid 60 minutes). Save the file and analyse it on disk; never read the CSV
   back into the conversation. When the user wants an answer about winning elements or
   creatives, use `plug_list_creative_elements` or
   `plug_list_winning_media` / `plug_list_losing_media` instead. In the performance file an
   empty `results` cell means unmeasured for that creative, never zero, `cell` (meta-ios,
   meta-web, tiktok-android, ...) counts a different result in each value, so compare creatives
   within one cell, and early / hold views are defined differently on Meta and TikTok, so compare
   them within one platform. `grain='ad'` gives one row per ad per day instead of one per
   creative inside an ad; use it when results have to reconcile with the ad's totals.
7. **Signed URLs expire.** Brief images and creative images last 30 days; files for a tool
   (exported PNGs and PSDs, brand-kit reference images, download links) last 60 minutes.
   Re-call the tool for fresh URLs instead of retrying dead ones.
8. **Visuals render in MCP-Apps hosts** (claude.ai web, Claude Desktop). In other hosts the same
   tools still return every URL; link them instead of describing missing images as an error.
9. **Tag numbers mean two different things.** On the tags tools, `x_lift` is prevalence (how much
   more often the element appears among winners); never present it as a cost multiplier. The
   effect size is `median_metric` vs `sample.median_metric` (the typical ad) and `median_ratio`.
   A `mixed` value is over-represented on one side but its cost disagrees: Plug claims nothing
   about it, and neither should you. Name it as untested, not as a winner or loser.
10. **The tools ask instead of guessing.** A CPA is always one named event: when the user names
   one, pass it as `event`, the same parameter on every creative tool (`event_key` and `kpi`
   still work for one release). One event vocabulary across the three families: reuse
   `population.metric.event_key` from any other Plug answer, and the display name works
   too. When they don't name one, the page resolves one (the account's BOF primary KPI
   setting, else the clearly dominant event) and says how in `kpi_resolution`. If neither is
   clear the tool returns an error `kpi_required` with `available_events`; a label or account
   that does not exist exactly returns an error `scope_required` with `candidates` (never guess
   a label from the user's words, "Sweden" is not a label until the list says so). Your move
   is to ask the user, then call again naming the value exactly as listed. Pass the resolved
   event back when paginating with `cursor`.
11. **Documents arrive as text.** `plug_get_workspace_document` returns a document's extracted
   text (links keep their targets, images become markers). In a client with file access
   (Claude Code, Desktop with shell), prefer downloading `full_text_url` (valid 60 minutes)
   and reading the file from disk for large documents, the same way the CSV export works. If
   `truncated` is true, the inline text is not the whole document: fetch `full_text_url` for
   the rest, or say so and link the document's `url`; never present the cut text as complete.

## Recipe: use a published document (competitor report, Pulse)

1. `plug_list_workspace_documents(advertiser_id)`: what Plug has published for this customer.
2. `plug_get_workspace_document(advertiser_id, slug)`: the document's content as text.
3. Treat a competitor report as evidence for creative decisions: what the competitor runs that
   this account does not (and the reverse), which patterns to avoid fighting head-on, and which
   brief candidates the report's findings support or kill. Cite the report's own numbers, and
   use the preserved links when the user wants to see a competitor's actual ad.

## Recipe: how the account or a campaign did

1. `plug_get_performance(advertiser_id, ...)`: the whole advertiser, one ad account, or the
   campaigns `scope` names in the user's words ("Prospecting Thailand"), Meta and TikTok in one
   answer. One call answers a comparison: `compare='previous'` (the days just before),
   `'year_ago'`, or explicit `compare_start_date` / `compare_end_date`; `group_by='month'`,
   `'week'` or `'day'` gives the trend, `'campaign'` the campaigns by spend.
2. Each row is one event in one currency, because each ad counts on its ad set's own event:
   never add results or costs across events, and add money only within a currency (`totals`).
   Quote `population.description`, and say when `days_with_spend` is below `days`.
3. Add `plug_list_moves` with the same `scope` for what Plug says to do about it.

## Recipe: daily account review

1. `plug_list_moves(advertiser_id)`: the Moves to make, the same list and counts as the Plug
   Moves page, by type and biggest spend first. `type` narrows to one of the page's types,
   `persona` to the Moves about one of the brand's personas.
2. `plug_get_move(recommendation_id)` for anything the user wants to act on: why, the evidence
   behind it, and for a Refresh its creative briefs. A Launch Move is an approved brief ready to go into
   its ad set (its row's `launch` names the briefs and the ad set; `ready_to_launch` holds those with no ad
   set on the page): launch it with `plug_get_ad_launch`, then `plug_create_ads` once the user agrees.
3. Summarise by type, lead with the highest-impact item, and link each Move's
   `plug_app_url` so the user can review and act in Plug.
4. When the user acts on a Move, do it in Plug, as the Moves page does: `plug_update_move` marks
   Moves done or ignored, undoes that, or sets a note, and `plug_update_move_ads` pauses a Pause
   Move's ads once the user agrees to the list; when they want those ads running again before the next Moves run,
   `turn_back_on` shows them the ads Plug paused and turns them back on once they agree. A budget or cost per result goal Move's `change`
   (from `plug_get_move`) shows today's value in Meta beside the Move's; `plug_update_move` with `value`
   writes it, and `put_back` undoes it until the next Moves run. A value rule Move ("Adjust bidding") works the
   same way: `value` is the percent to bid lower on every slice, or `percents` sets it per slice, and `confirmed`
   goes with the `shown_code` of the change the user agreed to. Turn the user's words into the exact value yourself,
   and pass `confirmed` only when they asked for exactly that change ("make it 7,500", "put it back") or
   agreed to it after you showed it; a question, a maybe or another number is not a yes. Without
   `confirmed` Plug returns the change in words to show them. Other changes happen in their own
   tools (Meta Ads Manager, or Meta's own MCP if they have it connected) with explicit human
   approval per change. Plug recommends; the human decides.

## Recipe: let an agent act on Moves

1. `plug_list_agents(advertiser_id)` gives the agents, the blocks one is built from with their limits, and `why_off`
   when no agent can be on in this workspace: say that first. An agent with `cannot_act` is on and does nothing
   until the team fixes what it names, at its `fix_url`; `cannot_act_in` is the same for some of its ad accounts.
2. Turn the user's words into blocks: "pause ads that lose for a week, at most 10 a day, tell #ads" is the
   trigger, the days condition, the daily limit, acting on the Move and a Slack post. Ask only for what they left open.
   The trigger covers the whole workspace unless its `ad_account_ids` (ids or names) or campaign `labels` say less.
3. `plug_update_agent` returns a preview before anything is on. Show it, and pass `confirmed` with its
   `confirm_code` once they agree. Turning an agent off needs no yes.
   Deleting one is shown first too, and cannot be undone: to stop an agent for a while, turn it off.
4. "What did it do?" is `plug_list_agents` with `agent_id`, then `run_id`: say what it did (`words`), what
   went wrong (`trouble`), what it left and why.

## Recipe: make creatives from a brief

Use the `make-creatives` skill, which comes with the Plug plugin
(https://github.com/pluuug-net/plug-for-agents): any static or video, from a brief or the team's
own material, made by Claude or the team's own tools and ending in a launched ad.

## Recipe: update the brand from the brand's own documentation

The case this exists for: the customer keeps their real brand guidelines somewhere else and wants
Plug's brand to match.

1. `plug_get_brand(advertiser_id)`: read what Plug currently holds. Note the `version`.
2. Compare it against the source the user gave you (a PDF in the conversation, a page, their own
   words). List the differences for the user before changing anything: what Plug has, what the
   source says.
3. `plug_update_brand(advertiser_id, …)` with only the fields that differ and the `version` from
   step 1; the client asks the user before it runs. Remember the merge rules: objects merge key by
   key, **lists replace whole** (send the full list you want, not just the additions), `null`
   clears a field. A version conflict means somebody edited the brand in the Plug app while you
   were working: re-read and re-apply, do not retry blindly. Report the before/after it returns.
   **The kit keeps a history, and conflicts wait for the user.** For a brand on the kit history, a change
   that contradicts what the kit already states (a "5% instant discount" against a "no discount framing"
   rule) is not saved: the answer lists it under `conflicts` while the rest saves. `plug_get_brand`
   shows every waiting change as `open_conflicts`, each on the kit field it would change. Tell the user
   about them. Decide one with `plug_update_brand(advertiser_id, conflicts=[{id, decision}])`, where decision
   is `accept`, `reject` or `undo`, only when the user says to. A rejected change is not proposed again. Standing
   rules for the creatives are the kit's `creative_rules`; `learned_preferences` is not written for such a brand.
4. Files are separate. `plug_create_brand_images` returns an upload ticket: run the `curl` if
   you have a shell, otherwise give the user the `upload_page` link. It takes images (PNG, JPG,
   WebP, HEIC up to 25 MB) and videos (MP4, MOV, WebM up to 200 MB), the same as the Plug app; say
   so before the user picks files. The upload answers which files were saved and, for each one that
   was not, why and what to do instead: tell the user exactly that. Never paste file contents
   into the conversation, and never ask the user to describe an image so you can store the
   description instead of the file.
5. Reference media has open categories and tags. Plug suggests both per upload; the user's own
   win (`plug_update_brand_image`). A file filed as `opening card` or `closing card` can start or
   end the brand's video storyboards, used as uploaded.
6. A brand rule can hold only for some products, personas or ad accounts: a product line with its own
   palette, one market's ad account with its own call to action. That is an entry (`kit_entries` in
   `plug_update_brand`): one kit field, who it is for, and the value. A brief made for them follows
   everyone's rules plus the entry (a palette entry replaces everyone's colours); no other brief sees
   it. Send one change per entry and leave the rest out; edit one by its `id`. `plug_get_brand` lists
   them as `kit_entries`, each with `for` in names: say the names to the user, never the ids.
7. Personas are the people the brand's ads speak to, in the brand's own words (`personas` in
   `plug_update_brand`): a name, who they are and what the brand offers them. Edit one by its `id`
   rather than removing and adding it again, so what carries it keeps it. Plug writes the list into
   `profile.audience_description` unless someone wrote that text themselves; the answer says which.
8. Custom tags are the brand's own way to sort its creatives (`custom_tags` in `plug_update_brand`):
   up to 5 tags of up to 20 values, one line on each value. Plug puts one value, or none of them, on
   every creative, within a day of a change. Read one with `plug_list_creative_elements(tag_name)`,
   and brief on a winning value with `winners_of` in `plug_create_brief_drafts`. Tags under
   `set_up_by_plug` are read the same way; only Plug changes them, and `winners_of` does not take them.

Links in `plug_get_brand` (`url` on each image) import straight into design tools such as Canva.

If the user hands you a brand book and wants Plug to read it, you have two routes. Reading the PDF
yourself and sending the values through `plug_update_brand` is usually better: the change lands on
the live brand. `plug_create_brand_images(target='brand_document')` hands the file to Plug's own
extractor instead, which lands a DRAFT that a human must review and save in Brand settings, and
nothing about the live kit changes until they do.

## Recipe: brief for an agency or creator partner

1. Map the user's words to this account's tag vocabulary before anything else. "Creator
   content", "UGC", "influencer" and "partner content" are `media_style` values; the account's
   own values come back on any tags read (`tag_name`, `tag_value`). Pass the ones that exist,
   never the nearest-sounding one: an unknown value is refused with the real values listed, and
   the right move is to ask the user which they meant.
2. ONE call: `plug_list_creative_briefs(advertiser_id, cohort_tags={"tags": {"media_style":
   ["Creator content", "UGC"]}}, partner='<who it is for>', ask='double_down' | 'new_angle')`.
   `ask='new_angle'` is for "something new / different / not what we run"; `'double_down'` briefs
   more of what already wins among those creatives. Without `ask` the same tool lists the briefs. Never build a brief out of the list tools by hand:
   a brief assembled from four reads is a fifth definition of what Plug already answers once.
3. Show the briefs first, then the evidence: `evidence` carries the approaches, the winning
   creatives and the winning and losing elements, each with what it was measured on. Say which
   creatives the figures cover once, in `subtitle`'s own words, and never twice. Its words are
   the reader's; the tool's parameter names never belong in a sentence you write.
4. An empty `briefs` is an answer, not a gap: `lead` says no Plug brief can be used and what was
   searched, `evidence` still carries the reads. Say what they show and write no brief of your
   own. Plug builds a brief from the Creatives data on the Creatives page; one written in a
   message is a proposal no screen shows and the user cannot open, keep or hand on.
5. A creative's Winner or Loser verdict is its peer group's across the account, not a verdict
   among the creatives you narrowed to. Tag-value verdicts ARE measured on those creatives only.
   Say which is which where it matters.

## Recipe: ask Plug to make new briefs

Use this when the user wants new creative briefs made ("two videos for the Testing campaign", "what should
we brief next?", "make our version of this ad"), not when they want to read the ones that exist.

1. `plug_create_brief_drafts(advertiser_id, ask)`: pass the user's own words as `ask`. Pass `earlier` only for
   what they already settled in this conversation that the ask leaves open, and `chosen` for ad sets,
   campaigns, approaches or creatives they already picked, by id. Nothing is written or charged.
2. Show the cards and the `lead` sentence (count, credits needed, credits left) as they come back. Say what is
   in `unresolved` (names Plug could not find) and `notes`. A recent brief that fits is offered free: say so.
3. A change in words goes to `plug_update_brief_drafts(draft_id, version, words)` with the version the user
   is looking at. On `stale_version` show the latest cards and apply the change again.
4. Only when the user agrees, `plug_create_creative_briefs(draft_id, version, confirmed=true)`. You read their
   reply, Plug does not: set `confirmed` only for a clear yes to these cards, in any wording or language, and
   not for a yes with a condition. Never make without the user having seen the cards for that version. `insufficient_credits` means nothing was
   charged: tell them what is needed and what is left. `too_many_open_briefs` means nothing was made or
   charged: the workspace has too many briefs on the way; tell them to ask again once some are ready.
5. A make returns at once. Tell the user the briefs take about 5 to 7 minutes for the text and about 15 for the
   first visual, and give the links. When they ask, or after that time,
   `plug_list_creative_briefs(advertiser_id, request_id)` shows each brief's stage; `plug_get_creative_brief`
   reads a finished one with its comments.
6. "Dislike the second one, too salesy" is `plug_update_creative_brief(request_id, number=2,
   reaction='dislike', comment='too salesy')`. It is saved under the user's name as the page's own and Plug
   learns from it. Apply a brief's comments when you make creatives from it.
7. Another ratio of a static ("give me 9:16") is `plug_export_brief_files` with that ratio, 1 credit. One beat of a
   video ("send frame 3 to Canva") is `plug_export_brief_files(brief_id, frames=[3])`: a 9:16 PSD and PNG of that
   frame, ready for the design tool; all the frames of one storyboard cost one export. The frame numbers, titles,
   timings and on-screen lines are `frames` in `plug_get_creative_brief`.
8. A competitor ad, the user's own idea, or an example of what they do NOT want, as a file: do not open links to
   ads. Call `plug_create_brand_images(advertiser_id, target='brief_reference')`, give the user the `upload_page`
   link, and when they say they uploaded, pass the `attachment_id` in `plug_create_brief_drafts(attachments=[...])`
   (or `plug_update_brief_drafts(attachments=[...])` for drafts already shown). Copy the user's own words about each
   file into the ask exactly ("exactly the same people and product styling", "just the idea", "only the captions",
   "this is what we don't want"): Plug reads them to decide whether the file is used or avoided, on which drafts, and
   how, and they outrank everything else about the brief except two floors (no other brand's logo, name, product
   or claims; this brand's own logo, fonts and colours). Never paraphrase or soften them. Each draft shows the file
   as "your video" or "your image" with Use or Avoid and the words it was given; say that back. A file still being
   read shows "reading" and its draft cannot be made until it is read (an image takes seconds, a video up to two
   minutes); ask the user to wait, then make it. An image is up to 20 MB, a video up to 200 MB and 90 seconds.
9. "Which briefs do we have for X?" is `plug_list_creative_briefs`: say "3 of 12" as it does and give its Open in Plug
   link, which opens the Creative Briefs page on the same view.

Do not write a brief yourself when Plug can make one, and do not fetch links to ads: ask the user for the image
or video file instead.

## Recipe: creative performance review

1. `plug_list_creative_approaches(advertiser_id)`: pass every dimension the user named
   (label, event, funnel, audience, format, period). A figure for a wider population is a
   wrong answer, not an approximation.
2. For any custom date range, use `plug_get_approach_history` (one approach, exact window
   totals) or `plug_list_approaches_in_window` (ranking): do not answer "that window is not
   available".
3. `plug_list_winning_media` / `plug_list_losing_media` for the actual creatives (widest
   window: `period='last_90d'`); `plug_list_creative_elements` for the elements to keep or drop
   (`outcome='winning'` / `'losing'`), how a trait splits and what was never made (`tag_name`), and
   what moved (`sort='change'`); verdicts are per metric, so pass the metric the user asked about.
   Winning media are the creatives the page's Summary shows: Winners by highest spend, and with
   fewer than three Winners the most promising Tests until three show, across every comparison
   group. Say which are Tests (better than similar creatives so far, not proven yet) and never
   call one a winner.
   With nothing else named, "which media are winning" means the defaults in rule 3: the dominant
   ad account, the last 30 days, active and paused creatives, the resolved event. Say so (it is
   `population.description`).

### Finished creatives and ads

- Use `default_ad_copy` on `plug_create_brief_drafts` for exact wording the user wants saved on new briefs,
  and on each group of `plug_create_briefs_from_creatives` for copy given with finished creatives (a sheet row).
  `plug_get_creative_brief` shows a brief's saved copy (`ad_copy`). `plug_update_creative_brief` with
  `default_ad_copy` changes only the fields given ("change the headline" keeps the primary text); an empty
  object clears it. Keep the user's wording and leave the field out when they have not supplied copy.
- When the user wants copy written, or the brief, its linked ads and the ad set's ads have none (plug_get_ad_launch
  shows them), use `plug_update_creative_brief` with `write_ad_copy: true` (and `adset_id` when known). Plug writes
  3 options from the brand's own past ads, the brief and the kit, and it costs credits once per call. Show the user
  all three with what each is based on. The first is saved when the brief had none; save another the user picks
  with `default_ad_copy`. Do not write the copy yourself when the user asked Plug for it.
- `plug_get_ad_launch` shows saved copy and linked-ad copy. Use `copy_from_adset_id` with `brief_ids`
  to see wording from the selected ad set. `plug_create_ads` uses saved copy for omitted text fields.
  User-supplied launch copy overrides it for that launch.

- For a request about preparing or launching ads described in a table, workbook, pasted rows, or files,
  follow the intent in the conversation. Use the source you can already read. Find the ad instructions
  by their content, regardless of tab names, column names, language, or where headers start. Match media
  variants to the same source row. Keep copy, landing URLs, and row references exactly as supplied.
- Call `plug_get_ad_launch_row_review` with a stable source ID and the mapped rows. Use the meaning of each
  status and the user's scope. Exclude existing live entries and intentionally skipped rows. Unknown
  statuses or unclear columns need review. Report zero eligible rows when appropriate. For a preview
  request, stop at the review. If the user wants to create ads and mode is unclear, ask paused or live.
- For eligible rows, use the files or links the host can access. Flag the exact row and file when a
  link cannot be opened. Upload accessible media with `plug_create_brand_images(target="brief_final",
  files=[...])`, using each returned direct upload or its upload page. Keep one group per creative,
  reuse upload IDs on retries, and review again to obtain stable brief preparation request IDs.
  On a fresh review, reuse each brief_prepared row’s brief_id and skip its upload and creation.
  Keep the source and row identifiers stable across chats. Use a new row identifier for a replacement creative.
- Call `plug_create_briefs_from_creatives` with those groups and request IDs. Present the tool's credit
  confirmation as part of preparing the ads. Carry each source row forward to its resulting brief ID.
  After Plug reads the briefs, call `plug_get_ad_launch` and present the exact copy, URL, placement files,
  proposed ad sets and reasons, and paused/live mode together. Use the same per-brief destinations and
  supplied copy in `plug_create_ads` with `adsets_by_brief` and `copy_by_brief`. Existing launch checks
  and approval apply. Retain the launch request ID and resulting launch ID for retries and report
  results by source row and ad set. Reopen the same launch if Meta's outcome is uncertain.
- Upload finished files with `plug_create_brand_images(target="brief_final")`. Attach the returned
  upload IDs with `plug_update_creative_brief(add_files=...)`. Keep translations on their source brief.
- Use `plug_create_briefs_from_creatives` for creatives made outside a Plug brief. Group sizes of the
  same creative together, show the person the groups and price, then ask before adding.
- To launch finished briefs, call `plug_get_ad_launch(advertiser_id, brief_ids, adset_ids)` to see each
  ad set, what blocks a brief and the link, button and URL parameters Plug will copy from an ad already in the
  ad set. A headline is required. When a brief has `copy_from_linked_ads`, offer that wording first, naming the
  ad it came from and letting the person pick a version; for a Plug static, offer `suggested_headline`. Keep
  each brief's copy to that brief. Otherwise have Plug write it (`write_ad_copy` above), not your own. Show the
  person the plan, then call `plug_create_ads`.
  The first answer of `plug_create_ads` creates nothing: it draws each ad as it will look in Feed and in Story (the
  brief's file for that placement, the copy, the link's domain and the button), as the launch panel does. Show it, ask
  the person, then call again with `confirmed=true` and the `confirm_code` it returned (it ties the yes to exactly what
  was shown; change anything and you need a new preview). The same goes for `plug_update_ad_launch`. A result whose `status` is `needs_user_yes` made nothing: never
  tell the person ads were created from it.
  A brief made from uploaded creatives carries `suggested_adsets`: the ad sets its language, market and city fit, or
  `no_suggestion_reason` when none does (tell the person that reason and ask which ad set they want). When
  `adset_chosen_by` is "plug", propose those per brief (say why, and flag a crowded one) instead of one ad set
  for every brief. Check the chosen destinations with plug_get_ad_launch using the same
  `brief_ids` and `adsets_by_brief` you will send to create. Launch with `adsets_by_brief` so each brief goes only into its own ad sets.
  One ad is made for each brief in every ad set, with every size of its files, paused or live as the person
  chose. Plug links each ad it makes to its brief itself. Report what Meta has now (running, in review, flagged),
  never "created" as success; call `plug_get_ad_launch(launch_id=...)` later for Meta's current status, or with
  no brief and no launch for the launches still being made. Ads that were not made are made with
  `plug_update_ad_launch` after the person agrees.
- A regenerated or re-uploaded file does not reach a live ad by itself. plug_get_creative_brief marks such an ad with
  `creative_update`, and `plug_get_ad_launch(stale_ads=true)` lists every one. Say which sizes are newer and, after the
  person agrees, call `plug_update_ad_launch` with `ad_id` (or `ad_ids`) and `edit={latest_creative: true}`; the ad goes
  back to Meta review. To change the copy of live ads, pass them in `ad_ids` with the new text; to change only future
  launches, save it on the brief with `plug_update_creative_brief`. Pause or turn on every ad of a brief with `ad_ids`
  and `edit={live: false}`.
- To change an ad Plug already launched (a forgotten end date, new copy, a different link or button, pause or turn
  on), use `plug_update_ad_launch` with `ad_id` (or `ad_ids`) and `edit`; do not go to Meta's API. The same tool
  also retries ads that were not made (`launch_id`, no `edit`). Show what will change and ask once for all the ads.
- A leads ad set (`lead_ad` true in plug_get_ad_launch) opens an Instant Form on Facebook, not a landing page. Its
  `lead_forms` lists the forms it can open: the ad set's own first, then the account's by use, each with ids and the
  ads using it (Meta shows form names only when the connection allows it, `names_available`). Ask which form, then pass
  `lead_forms=[{adset_id, form_id}]` to plug_create_ads; with none passed the ad set's current form is used, and an ad
  set with no known form is refused before anything is created.
- When Meta refuses an ad for a field Plug does not set (it names the missing or wrong field), do not give up: read an
  ad or ad set that already works with `plug_get_meta_object` (for example `creative{object_story_spec,asset_feed_spec}`
  on an ad in the same ad set), then pass that field to `plug_create_ads` as `creative_extras` (the ad's creative) or
  `ad_extras` (the ad itself), exactly as Meta shows it. Show the user the extras with the preview. Meta checks every ad
  before any is made, so a wrong field is refused with Meta's own words and nothing is created. Plug keeps who posts, the
  files, the ad set, whether the ad runs and its tracking; those cannot be passed.
- Each ad account's launch settings (URL parameters, tracking, Advantage+ creative per enhancement) are read with
  `plug_get_ad_launch(ad_account_settings=true)` and changed with `plug_update_launch_settings`, the same as
  Settings > Ad launching in the app. Omit link_tracking to keep saved UTMs, pass an empty string to disable them,
  or set copy_link_tracking=true to use automatic ad-set tracking again. Show the effective website and offline
  tracking IDs and custom enhancement choices when asking for launch approval. When ads already launched there run
  without the URL parameters or enhancement you set, the answer's `launched_ads` says how many: ask once whether to update
  them too (it sends them back to Meta review and can restart learning), then call it again with `update_launched_ads`,
  `confirmed=true` and the `confirm_code`, or with `not_now=true` when they do not want it. To bring older ads in line
  with a setting that is saved already, set it again, naming only that one. It runs on its own; `plug_get_ad_launch(ad_account_settings=true)` says how
  far it is and which ads Meta refused.
- When a different ads tool creates ads from a Plug brief, call `plug_update_creative_brief(link_ads=...)` in
  the same turn with each platform and ad ID. Link ads even if paused.

For a destination-specific brief recommendation, pass the user’s audience, market, campaign or ad set in the ask. Plug uses that view’s winners and keeps an explicitly requested format. A view with no winners starts with a scoped approach.
