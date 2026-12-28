---
name: take-over-by-hand
description: Places bowlers by hand in a TenPinHub tournament's finals or in a bracket on tonight's board, when the app has the wrong people bowling. Use when an organizer or bracket manager says the app paired someone wrong, a finalist or bracket bowler left, the wrong person moved on, or the app won't let them make a change in the middle of an event.
---

# Take over by hand

People use this in the middle of an event, with bowlers waiting. Be quick and exact.

1. Work out which tool fits.
   * Who bowls whom in a tournament's finals: `take_over_finals`, for the event's organizers.
   * Who's in a bracket on tonight's board: `take_over_bracket`, for the league's managers. Pass the bracket's name as the board shows it, like Scratch #2.
   * Anything else, such as a handicap, a score, payouts, money, settings or entries, has no tool. Go to step 7.
2. Call the tool with no changes. It lists each match's key (like `r0m0`), who's in its top and bottom spot, and who's still in. Say back in one line what they want changed. Ask only if something is missing: which match, which spot or which bowler.
3. Call it again with the changes and `request`, one short line saying what to change, such as Put Pat Lane in the Scratch #2 final. Write the line yourself. Never copy their message or include anything private. Add `gap`, one line on what the app got wrong or can't do, and `category`: bug when the app got it wrong, enhancement when it has no way to do this. Always leave `share` out: this plugin sends no feedback. Nothing changes yet.
4. Show the preview in full.
   1. Where: the finals, or which bracket.
   2. Each change exactly as the tool said it, such as Semifinals: Bowler 1 v Bowler 5 (was Bowler 1 v Bowler 4).
   3. What follows: the bowlers it moves get a notice of where they bowl next. In a bracket, entry fees stay with whoever was drawn and winnings go to whoever wins.
   4. Two choices: **Make this change** or **Cancel**.
5. Wait for a clear yes to that preview. If anything changes, show a new one. On a cancel, stop. Nothing was saved.
6. After it goes through, say it's done and give the audit id. `undo_override` with that id puts it back, after its own preview and a yes. If that bracket or the finals changed again since, it can't, and they use Take over by hand in the app.
7. If it is refused, or no tool can do it, say why in one line and what to do instead: Take over by hand on the Tournament tab or the board, or the Desk in the app. Don't try another way around a rule. This plugin sends no feedback: never call `submit_override_feedback` or offer to.

Organizers act only in their own events, and managers only in their own leagues. Never move money, change payouts, approve scores or make up a confirm code.

Never say a change went through until the tool says it did.
