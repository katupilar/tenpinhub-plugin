---
name: secretary-autopilot
description: Runs a league secretary's or treasurer's week in TenPinHub. The weekly check of the recap sheet (missing scores, subs and new bowlers without averages, scores far off average, handicaps that don't match, an old sheet), dues (who's behind, Venmo to confirm), USBC registration, and a draft recap or announcement for team captains. Use when an officer asks for the weekly check, whether this week's sheet is right, who's behind on dues, who isn't registered with USBC, or a recap for the captains.
---

# Secretary autopilot

For the league's officers and its manager. TenPinHub checks the role on every call; if a tool says they aren't an officer, tell them so and stop.

**Blockers first, warnings second, the draft last.** Staff read this between other jobs: lead with what they have to fix.

## The weekly check

1. `league_audit` (with `week` as YYYY-MM-DD for a week other than the newest). It returns:
   * `blockers.missingGames`: someone bowled part of a night and a game is missing.
   * `blockers.sheetIsOld`: the newest sheet is more than 8 days old, so standings may be behind.
   * `warnings.noSettledAverage`: subs and new bowlers with no average or under 9 games.
   * `warnings.farFromAverage`: a game 90 or more over, or 80 or more under, the bowler's average.
   * `warnings.sameAverageDifferentHandicap`: the same average carrying different handicaps.
   * `draftCaptainRecap`: the standings top and the night's highs.
2. For the league's handicap formula, read the resource `tenpinhub://leagues/{leagueId}/rules` (and `tenpinhub://docs/bowling-rules` for how TenPinHub figures it). Don't work out a handicap table yourself: point to the bowlers that look wrong, and say they fix it on the recap sheet in the app (Desk › Recap).

Answer in this shape:

```
Fix first
* …each blocker, with the bowler and the game

Look at
* …each warning, one line

Draft for the captains (copy and send it yourself)
> …the draft
```

Nothing found: say "Nothing to fix this week" and give the draft.

## Dues and USBC

* `league_dues`: who's behind and by how much, Venmo and Zelle waiting to be confirmed, what should be in the bank, who isn't a USBC member yet.
* Putting in dues someone paid: `take_dues` ("Where's Dallas paid $80 cash"). Confirming Venmo: `confirm_dues`. Both return a preview first. Show it, wait for a clear yes, then call again with the confirm code. These are the only things here that write anything.

## Drafts, never sends

Anything for other people (a captains' recap, a reminder about dues, an announcement) is a **draft** for them to copy. Label it "Draft". You never send email, texts or notices, and no TenPinHub tool here does either. Keep drafts short, friendly and factual, using only numbers the tools gave.

## Never

* Change scores, averages or handicaps: those come from the recap sheet in the app.
* Guess at a missing game or a sub's average.
* Show one bowler's dues to another bowler who isn't an officer.
