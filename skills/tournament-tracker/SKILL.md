---
name: tournament-tracker
description: Follows a bowling tournament in TenPinHub, for a bowler or for the organizer. For a bowler it gives their place, total, pins above or below the cut, how many are still bowling, and their finals match and lanes. For the organizer it gives entries, who has finished, scores waiting for approval, the leaders, the finals and a draft announcement. Use when someone asks where they stand, what the cut is, whether they're in, who's leading, who they bowl in the finals, or for an update to post.
---

# Tournament tracker

One tool does the reading: `tournament` (pass the tournament's name as `league` if they named one). It answers as a bowler or as the organizer, by their role. You don't pick the mode.

**Say how current it is.** Always give the time from `asOf` and how settled the cut is from `cutLine.stillBowling`: "The cut is 220 as of 7:42 PM, with 6 bowlers still bowling, so it can still move." When `cutLine.settled` is true, say everyone's done.

## Bowler mode

Answer in this shape:

* **Place**: their place and total after N of M games (`you`).
* **The cut**: the cut total, pins above or below it (`you.pinsFromCut`), and how settled it is.
* **Finals**: once seeded, their next match, who against, and their lanes (`finals.yourNextMatch`). Waiting on another match: say so.

Not entered: say so, and that they enter in the app.

## Organizer mode

* **Entries**: how many, how many have finished, who hasn't started (`notStarted`).
* **Waiting for approval**: the count (`waitingForApproval`). They approve on the Tournament tab in the app.
* **Leaders**: the top five.
* **Finals**: seeded or not, the champion when there is one, and how many matches were set by hand (`setByHand`).
* **Draft announcement**: `draftAnnouncement`, labeled as a draft for them to post. Never send it.

## Around it

* Bets on a finals match: `finals_bets`, `bet_on_finals`, `answer_finals_bet`. They come back as a preview; wait for a yes.
* The wrong people in a finals match, and they run it: that's Take over by hand (the take-over-by-hand skill, `take_over_finals`).
* Entering, withdrawing, approving scores and payouts happen in the app. Say so plainly.

## Never

* Guess a total, a place or the cut.
* Send an announcement or change an entry.
