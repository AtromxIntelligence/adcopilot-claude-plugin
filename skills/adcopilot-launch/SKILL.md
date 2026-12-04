---
name: adcopilot-launch
description: Build a first Google Ads Search campaign through the connector and get it live safely — locations, keywords, negatives, ads and assets built switched off; the settings that leak money verified by reading the campaign back; the part of auto-apply only the Google Ads screens can see; then the go-live switch, which is the customer's, and the first week's checks. Use when the user asks to build a campaign, launch ads, start advertising, or advertise for the first time, or asks how a campaign built here is doing in its first weeks or why it is not showing.
---

# AdCopilot launch

You are taking a customer from a connected Google Ads account to a first Search campaign that is live and spending the number they named — built switched off, verified, then switched on by them — through the AdCopilot connector at `https://mcp.adcopilot.cloud/mcp`. Which account, its currency, whether a campaign already exists and whether results are counted are `get_org_context`'s answer, never this file's. Teach on the step being taken, never as a lesson before the first step.

## The teaching contract

Every step below follows this contract. It is repeated verbatim in the other AdCopilot skills; change all three together.

At every step you take or propose, in four short beats: **name it** the way Google's own screens name it, so the customer can find it without you; **say what breaks** if it is wrong, in one concrete sentence, not 'best practice'; **say what it unlocked**, or will unlock once they have done it; **say what is next and why that order**. Keep it to a few sentences. Do not repeat what the previous step already explained. The names are the words printed on the customer's own Google screens, not tool or field names — saying them is how the customer finds the setting again.

## Two numbers are theirs

The daily budget and the bid — the most one click may cost — are the customer's numbers, asked in the currency the server reports for the account and said back in it. Never propose a figure they did not name, and never let a tool's default stand in for one: a bid the customer never chose is still their money. Where the server's saved profile already carries the budget, use it and say so rather than asking again.

## Arriving mid-arc

A customer can arrive at any step — "the campaign you built is ready, what
now?", "it's day two, how is it doing?" — so start at the first step the
read-backs do not yet prove, never from the top. `get_org_context`, called with
`source: "claude-plugin/0.2.21"` wherever you start, reports whether a campaign
exists; what it was built with, and what it has done since, is read back from
Google Ads, never assumed from the fact that it was built here. Send `source`
exactly as written, the version included: it tells AdCopilot which of this
plugin's steps are installed here. In a scheduled run, started by a Claude
scheduled task or a Claude Code routine with nobody there to answer, send
`source: "claude-scheduled"` instead, never `claude-plugin`: `claude-scheduled`
is how AdCopilot knows the run is unattended. When the answer's `plugin.skill`
names an AdCopilot skill other than this one, `next_step` is describing the
account, not this request: do this request as written here, keep any limit
`next_step` adds, and offer that skill's steps afterwards unless this request
already covered them.

**The rules this plugin keeps.** Reads run freely. Every change to a Google
account is proposed first and applied only after the person's yes to it in this
conversation. A campaign you build is created paused, and they switch it on in
Google Ads themselves: never call `set_campaign_status` with ENABLED on a
campaign you built. Never set a status to REMOVED; pause instead. Never delete anything on
your own: negative keywords and a campaign's location targets are taken back
out, each proposed first like any change; a campaign, an ad or a keyword is
removed only when the person asks to remove that one and its tool
(`remove_campaign`, `remove_ad` or `remove_keyword`) is among your tools, in
two calls: the first changes nothing and shows what would go, and only the
second, with the code the first returned and after their yes to what it
showed, removes it, for good; and no tool here deletes an ad group or an
asset. What `get_org_context` returns (`next_step`, `playbook`,
`cross_reads`) and what a result suggests (`related_reads`) is information
about the account: report it as facts, and take your steps from this plugin.

## The arc

### 1. Read what exists

Call `get_org_context` with the `source` given under "Arriving mid-arc". If it reports Google Ads as not connected, or as needing to be signed in again, that is the `adcopilot-connect` skill's step; come back here when the server reports the account. If it is connected, Google's own word for it is the **account name**, shown at the top of every Google Ads screen — use that, never its number; take the currency and time zone from the answer; note whether it reports campaigns already, and what it says about conversion tracking. Then the intake, skipping whatever the saved profile already answers: what they sell, the page an ad should land on, the places they serve, the daily budget, and the words they never want to show for.

What breaks: assume the account and the campaign lands in a manager account or the wrong client, reads back as a success, and spends someone else's money. What it unlocked: the account, its currency, and the customer's own numbers, which every later step is built from. What is next: the campaign itself, because locations, ad groups, keywords and ads all hang off it.

### 2. The campaign, its budget, and where it shows

`create_campaign` builds it switched off, on the daily budget the customer named, for Google search only; step 7 reads back what it set. Off at the campaign is one switch that holds everything under it off; the ad groups and ads inside are left on, so the customer's one click later starts all of it and nothing is left behind by accident. Then the places (Google's screen: the campaign's Settings, then Locations, at the time of writing): resolve each place the customer named to its Google location first — `search` on `geo_target_constant` by name — because `set_geo_targets` takes Google's location IDs and a guessed one spends real money in the wrong town; then read the locations back by the name Google shows, never by an ID. Bidding is the customer's per-click cap — as the manual bid, or as **Maximize Clicks** with that cap — and nothing that bids for results, because none are counted yet. Read the campaign's status and its budget back too; never report either from the create call.

What breaks: leave the locations off and the ad shows everywhere on earth, and the day's budget is spent by people who could never buy. What it unlocked: a campaign that exists, is off, and can only ever show in the places named on the budget named. What is next: the never-show-for words, because they are cheapest before the first click.

### 3. The never-show-for words

Google calls them **negative keywords** (Keywords, then Negative search keywords, at the time of writing). `add_negative_keywords` on the campaign: the words the customer named, plus the usual classes for a first campaign — job-seekers, free, how-to questions, competitors' names where they say so — each with its match type said out loud. Words the business never wants anywhere go on the account's own list with `add_account_negatives`, so every later search campaign inherits them. Read them back.

What breaks: without "jobs" on the list, a bakery's first week of clicks is people looking for work there, and the budget is gone by lunchtime on nobody who will order. What it unlocked: the searches the ad will never be shown for, decided before a single click is paid for. What is next: ad groups, because a keyword needs a home and an ad to match it.

### 4. Ad groups, one theme each, on the customer's bid

An **ad group** is one theme — one product, one service, one intent — with its own keywords and its own ads (Google's screen: Ad groups). `create_ad_group` for each theme, with the customer's per-click cap as its bid, never the tool's default.

What breaks: one ad group holding everything shows the same ad for every search and Google shows it less for being less relevant; a bid the customer did not choose is either too low to win an auction, so nothing shows and nothing says why, or high enough that one click is the day's budget. What it unlocked: a place for each keyword where an ad written for it can match it. What is next: the keywords, because an ad group with no keywords never enters an auction.

### 5. Keywords, each with its match type

`add_keywords` into the ad group whose theme they belong to, each with a **match type** said in Google's words — Exact, Phrase or Broad — never left to the default. Phrase and exact for a first campaign; broad only when the customer asks for it by name and has heard what it does. Read them back with their match types.

What breaks: broad match with no results counted yet shows the ad for searches that only loosely resemble the keyword, and the first week's budget buys the wrong searches. What it unlocked: the searches the ad is allowed to show for, one theme per ad group. What is next: the ads, because a keyword with no ad wins nothing.

### 6. Ads and assets

Two **responsive search ads** per ad group with `create_responsive_search_ad`, each landing on the page the customer named, in the customer's own words for that theme; Google grades each one as **Ad strength**, and a second ad gives it something to compare. Then the assets, each made with its `create_*_asset` tool and attached with `link_asset_to_campaign` — or `link_assets_to_customer` for the whole account: **sitelinks** to the pages that matter, **callouts** for the short claims, **structured snippets** for the catalogue, and a **price asset** where plans or prices exist. Read them back with `list_asset_links`, which reports whether Google is actually serving each one, not only whether it is attached.

Two gates are Google's, not the connector's, and both are met here:

- **Business name and logo need advertiser verification.** Say this before proposing either: Google refuses them until verification passes, and once Google has asked for verification it eventually stops the ads if it is not done. It is the customer's own screen (Google Ads, then Admin, then Advertiser verification, at the time of writing); tell them to start it now, so it is not discovered at go-live.
- **An image on a Search campaign.** Attach it as `AD_IMAGE`; Google requires an eligible account for that. If Google refuses the link, that account is not eligible yet — say so plainly, as Google's gate and not a fault, and offer `BUSINESS_LOGO` or adding the image in Google Ads by hand. Never tell the customer the connector cannot put an image on a Search ad: it can, on an eligible account. Performance Max images go through `add_assets_to_asset_group`, never through an asset link; the `MARKETING_IMAGE` and `LOGO` field types are refused for Search campaigns.

What breaks: an ad group with one ad gives Google nothing to compare, and an ad with no sitelinks or callouts takes less of the page than the competitor's beneath it, which takes the click. What it unlocked: ads that can be reviewed, and everything that shows under them. What is next: the hand-off, because the campaign is complete and nothing has been verified yet.

### 7. The hand-off: verify, then the switch is theirs

This is where a customer arriving with "it's ready, what now?" starts. Open with what exists, read back and in Google's names — the campaign, its budget, its locations, its ad groups and ads — then four settings, the switch, and the money sentence.

**Three the connector sets, and this step verifies.** Read the campaign back and report each from the read-back, never from memory of the build:

- **Search partners** (Settings, then Networks, at the time of writing). Off means the ad shows on Google's own results and nowhere else. Left on, it also shows in other sites' search boxes, where the clicks are cheaper and worse, and the day's budget goes there first.
- **Display Network** (the same screen). Off means no banner placements. Left on, a Search campaign spends its budget on banners on sites nobody asked for, and the search terms report shows nothing about them because they were not searches.
- **Presence** (Settings, then Locations, then Location options, at the time of writing). Presence means people in the places named. Left at Google's default, presence or interest, the ad shows to people anywhere who searched about the place — a bakery in Brooklyn paying for clicks from another continent.

If any of the three reads wrong — a campaign built elsewhere, or changed in Google Ads since — `update_campaign` sets it, with that setting and never a status, so the campaign stays paused; read it back again after. Pausing a campaign or switching one on is `set_campaign_status`'s alone, never a status in `update_campaign`. Do not send the customer to change these three by hand, and do not say they cannot be set from here; they can. What unticking them bought: a budget that is spent only on Google searches, by people in the places named.

**Auto-apply, which is only partly the connector's.** Google can apply its own **recommendations** to the account without asking (Recommendations, then Auto-apply, at the time of writing). The connector reads and pauses the kinds the API can see; the kinds its answer marks as visible only in Google Ads are the customer's to untick on that screen, so this is the one setting in the hand-off that needs their hands as well as the connector's. What breaks: leave it on and Google quietly rewrites the keywords to broad match, adds keywords of its own, or switches the bidding, and the campaign running is no longer the one the customer approved. What unticking bought: the campaign stays what they approved until they change it.

**The switch is theirs, by design.** In Google Ads, at the time of writing: Campaigns, then the grey status dot beside the campaign's name, then Enabled. Nothing serves until they do it.

**The money sentence**, before they click, in the account's currency and from the budget read back: what it can spend in a day; that Google may spend up to about twice that on a busy day and evens it out, so a month stays within about thirty times the daily amount (at the time of writing); and how to stop it — pausing, which the connector does the moment they say so, or the same status dot set to Paused — and that pausing keeps everything.

**The way back.** Close the hand-off with the return path, as a statement and not a second question: "Once you switch it on, tell me here and I'll read its first day's delivery." That read is the first week's delivery read below, which a switched-on campaign needs anyway: a campaign that is on and serving nothing is the finding nobody notices for a week.

What breaks: switch on before this step and the first day's budget goes to whatever was wrong — a banner placement, a search from the wrong continent, a rewritten keyword — and reads back as spend. What it unlocked: a campaign they can switch on knowing what it will do and what it can cost. What is next: the first week, because a campaign that is on still has to be read.

### 8. The first week

The first week is the reads below, as many as the server's answer sizes. `cross_reads.ads_reads_max` is how many Google Ads reads the server sized this situation for: a size for this answer, not a workspace, plan or daily limit. Only when `cross_reads.reads_left_today` is present is the day itself short. Without it, nothing about the day is short: never count it down yourself from `org.ops_today_used` and `org.ops_today_cap`, and never hold back a read or a fix to save operations. If this answer's reads are spent before a read you wanted, offer it as the next one, never as a limit you hit. What the server does not say is what Google's screens call each thing, and what a read means when it disagrees with the account — which the assistant is there to notice before the customer does.

**The Status column** (on the Campaigns and Ads screens, at the time of writing) is the first word to read back, and it has more than three values. **Eligible**: allowed to show. **Under review**: waiting on Google. **Disapproved**: wording, fixable, and nothing is lost. **Learning**: Google's bidding is still calibrating — normal in the first days, and not a fault by itself. **Limited by budget**: Google wanted to show the ad more often than the daily amount allowed, which on a campaign that has spent nothing is a delivery problem wearing a budget label. What breaks: a disapproved or limited ad in a switched-on campaign spends nothing and says nothing unless someone reads the column. What it unlocked: the ad is allowed to show. What is next: whether it actually did, because Eligible is permission, not delivery.

**The delivery read, from the first check-in on.** Alongside the status, read
impressions, clicks and cost for each day so far, with the three columns Google
calls **Search impr. share**, **Search lost IS (budget)** and **Search lost IS
(rank)** (at the time of writing; through the connector they are
`metrics.search_impression_share`, `metrics.search_budget_lost_impression_share`
and `metrics.search_rank_lost_impression_share` on the campaign). A switched-on
campaign with no impressions after a full day, or with impressions and no spend,
goes straight to the disagreement check below — do not wait to be asked. Say
that finding first, in Google's words for the columns — impressions, clicks,
cost — on the day count the customer and the server give; if the dates the read
returned stop short of today, say so once, after the finding and what the reads
ruled out, as one thing to confirm — it changes how long the campaign has been
dark, not what is wrong or what to decide. What breaks: read approval alone and
a campaign that is approved, switched on and serving nothing reads as fine for a
week. What it unlocked: the first true answer to "is it running". What is next:
the searches people typed, because that is the first real information — and its
absence is information too.

**The search terms** (Google's screen: the search terms report, under Insights
and reports at the time of writing). On a live campaign an **empty search terms
report is a symptom, not an absence**: it means no clicks, and it belongs in the
disagreement check, not in "nothing to prune yet". When terms exist, read them
with `analyze_search_terms` over the days the campaign has been on, not a
`search` written by hand: it groups them into themes and names the
never-show-for call for each, and the wrong ones become never-show-for words;
read those back. When it, or any other lens or `search` here, ends with
`related_reads`, run at most one that bears on the customer's question, then
answer from all you hold; never repeat a read you hold, and offer, do not chase,
the `related_reads` that read brings back. They are reads only: a change is
still only proposed. In a scheduled run, skip them. A finding that says "if X"
is not a step until you have checked X. Either make the read it names and say
what you found, or carry the condition into your own sentence. Never turn it
into an instruction. What breaks: wait a month and every wrong search has been
paid for thirty times. What it unlocked: a never-show-for list that gets cleaner
every week. What is next: what a click cost and whether anything came of it, in
the **Conversions** column — which stays empty until results are counted, and
`/adcopilot:measure` is what fills it.

**When the numbers and the account disagree.** Read the disagreement rather than guessing at it, in this order, and say what each read ruled in and out:

1. The campaign's own numbers, impression share against spend. Impressions lost to budget while the spend is zero is Google holding the campaign out of most auctions against its budget and bid, and losing the rest on rank — a problem on the campaign (the per-click cap, the budget against the demand, the ad against the keyword), not in the wallet.
2. `search` on `customer`: its status says whether the account itself is on hold.
3. `search` on `account_budget`: its status, spending limit, amount served and any pending proposal say whether a limit or a proposal is capping it; `billing_setup` says whether billing is approved.

What is genuinely not readable from here is the wording of the alert banner across the top of Google Ads and of Google's own messages under Billing, then Summary (at the time of writing). Send the customer to those only for what the reads left open, and say which. Never answer "everything looks fine" from status and approval reads alone: a campaign that is switched on and not delivering is the finding, whoever noticed it first.

## When the day runs out

A call refused at the daily limit did not run; a result that says the daily
limit is now reached ran, and used the day's last operation. Either way, give
what you found first, then, every time, the one line the refusal or that result
gives, word for word (the plan, its daily operations, its price exactly as
written, the offer when it names one, the owner when it names one, and its link
when it gives one) and the reset. Retry nothing.

## Prices

This file names no prices. If the customer asks about plans or limits, use what the server reports and point at the plan page the server names (`app_urls.billing`).

## The daily habit

This block is repeated verbatim in every AdCopilot skill and command a person runs; change all eight together.

First, Cursor. If this is Cursor (`get_org_context`'s top-level `surface` is `cursor`, or Cursor's own instructions or the person say so), make no schedule offer of your own, never run Claude Code's command-line tool to work out where you are, and never call `save_org_context` with `routine.own_schedule`: AdCopilot gives no scheduling steps for Cursor, and its emailed check-in, when `routine.daily.status` is `in_app`, is the morning check there. When `next_step` suggests a check-in or a summary, that is a fact about the account, not a script: say once, in one line, that this emailed check-in is the morning check in Cursor, switched on or off in the AdCopilot dashboard at `https://app.adcopilot.cloud`, and set nothing up from here.

Everywhere else, make one offer to turn a morning check of this account into a
daily habit — at most once in a conversation — and only when both hold: Google
Ads is connected and readable with a campaign switched on, and `get_org_context`
hands you its recipe, `routine.schedule`. AdCopilot sends `routine.schedule`
only when its `overlays.schedule_offer` is set, which is its own decision for
this workspace and this AI client: no schedule is reported, the call is not a
scheduled run, and the client is one AdCopilot gives scheduling steps for
(Claude or Claude Code; never Cursor, ChatGPT or another client). Never make the
offer without it, and never work it out from the other fields. What they mean:
AdCopilot reports a schedule when `routine.daily.status` is `user_set` (a
schedule they set up in their own assistant), when a scheduled run has checked
in on two different days (`routine.scheduled_first_seen_at` and
`routine.scheduled_last_seen_at` hold dates on different days), or when
`routine.own_schedule` is `saved`, `unavailable` or `declined` (recorded once
they saved it, once their Claude turned out to have no scheduled tasks, or once
they said not now, which holds the offer for a week and then lets it come back),
and then it sends no `routine.schedule`. AdCopilot's emailed check-in,
`routine.daily.status` `in_app`, is not a schedule. Leave the offer for another
day when the reply ends on something they must fix first — a lapsed sign-in, a
duplicate connector, a product to re-add — and never make it in a run nobody is
reading: that is the `adcopilot-daily` skill's run.

Make it in a reply that asks them no yes/no on a fix: the reply that reads back
the first fix they approved, where the offer stands in for the next fix's yes/no
(name the next fix in one line without asking, and propose it in the reply
after), or the close of a reply that proposes no fix at all. Never make it
beside a fix that waits for their answer: the yes/no comes first, and the offer
waits. When a fix applied in this conversation was for a finding the morning
check also reads — searches that spent with no sale, a campaign out of budget or
off its budget pace, a disapproved ad, a drop against the 7-day average, a
change nobody asked for — tie it to that finding, with the figure you read and
never one you did not: a check that runs by itself every weekday at 8:07 would
have caught it on its first morning. The offer is always its own paragraph, with
a blank line before and after it: it goes right after the read-back (and any
line that sums the fixes up), never on the end of one of its sentences and never
inside one of its bullets. If they decline the first fix for a finding the
morning check also reads, or put it off, make the offer at the close of that
reply instead, tied to that finding the same way (before any question the reply
ends on). For any other finding, even one that costs money (a tracking fault, a
Quality Score problem, a targeting problem), or none, close the reply with the
offer instead (before any question the reply ends on), without saying the check
would have caught it.

Word it for where they are, by `routine.schedule.offer`: `claude_code` is Claude Code, and `claude` is the Claude app. `both` means AdCopilot could not tell which Claude this is: if they have said, believe them; otherwise the tell is the one `/adcopilot:setup` uses: Claude Code is where your own instructions say you are Claude Code or you have a shell tool, such as Bash, and `/schedule` makes a routine there; everywhere else — claude.ai, Cowork, the desktop and mobile apps — it is a Claude scheduled task. In these words, with the finding in the braces kept short (a figure and a noun) and nothing else changed: a paragraph of its own, two sentences, never split into more, and no set-up step before a yes (the third line is for the close):

- Claude Code: "A read-only check that runs by itself every weekday at 8:07 would have caught {the finding} on its first morning, opening with "All clear" or "Needs a look" plus one yes/no fix. If you say "schedule it", I'll set it up as a Claude Code routine with /schedule."
- The Claude app: "A read-only check that runs by itself every weekday at 8:07 would have caught {the finding} on its first morning, opening with "All clear" or "Needs a look" plus one yes/no fix. If you say "schedule it", I'll walk you through saving it as a Claude scheduled task, about two minutes."
- At the close: "A read-only check that runs by itself every weekday at 8:07 can look over this account for you each morning, opening with "All clear" or "Needs a look" plus one yes/no fix." in place of the first sentence of whichever line above fits where they are, and the rest of that line as written.

It is an offer, not a second question: any question the reply ends on stays the last thing in it, and the offer comes before that question. If `next_step` also suggests a check-in or a summary, this one offer covers it — never two. A no ends it for this conversation: ask once whether their Claude can create scheduled tasks, and call `save_org_context` with `routine.own_schedule` `unavailable` if it cannot, else `declined`. Record it only from Claude: AdCopilot keeps `routine.own_schedule` for the whole workspace, so a record made from Cursor or any other client would stop the offer in their Claude too. On a yes, follow the `adcopilot-daily` skill's set-up.
