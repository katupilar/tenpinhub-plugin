# TenPinHub plugin

League bowling from your AI assistant, through your own TenPinHub account.

## Install

Add TenPinHub from the plugin directory in Claude. The first time a skill needs your account, Claude opens TenPinHub so you can sign in and see what it can do. You can disconnect it any time in TenPinHub, under Me, Use TenPinHub with AI.

## Skills

| Skill | For | Say |
| :-- | :-- | :-- |
| league-night-copilot | League bowlers | "Get me ready for tonight." |
| secretary-autopilot | League secretaries and treasurers | "Run the weekly check on this week's sheet." |
| tournament-tracker | Tournament bowlers and organizers | "Where do I stand, and what's the cut?" |
| pro-shop-advisor | Bowlers | "How do my games hold up from game 1 to game 3?" |
| take-over-by-hand | Organizers and bracket managers | "Scratch #2 has the wrong person in the final. Put Pat in." |

## What its tools can do in your name

The TenPinHub connection has tools that send, sign up, record and change things in your TenPinHub account. This is every one that changes something.

**Send to other people**

* A side bet challenge to another bowler on tonight's board, who gets a notice: `challenge`. `answer_challenge` accepts or passes on one sent to you, and `cancel_challenge` takes back one you sent.
* A bet on a finals match at a tournament, to someone at the event or open to anyone there: `bet_on_finals`. `answer_finals_bet` accepts or passes on one.
* Your score for a game, to tonight's board for the manager to approve: `record_score`.
* Something the app couldn't do, to TenPinHub's fix list with your name on it, only when you ask for that: `submit_override_feedback`.

**Sign up, and add to what you owe**

* `sign_up` signs you up for tonight's brackets and side pots, or changes your sign up. The entry fees go on what you owe the person collecting.
* `withdraw` takes you off tonight's board before it's drawn.
* Accepting a side bet or a finals bet puts it on what you owe if you lose.

**Change who bowls whom**

* For a tournament's organizers, `take_over_finals` places bowlers in the finals by hand. For a league's managers, `take_over_bracket` does the same in a bracket on tonight's board. The bowlers it moves get a notice of where they bowl next. If that settles a tour stop's finals, the tour's bowlers hear their place, by email too if they chose event emails.
* `undo_override` puts back what one of those changed.

**Note dues paid**

* For a league's treasurer, secretary or manager, `take_dues` notes dues a bowler or team paid in cash, by check, Venmo or Zelle, and `confirm_dues` confirms Venmo or Zelle once the money shows in the account.

**Change your own account**

* `switch_league` sets which of your leagues and events it works in.

**Pay**

* No tool pays, charges or moves money. You pay the person collecting, or the other bowler, yourself.

The rest of the tools only look things up.

## What it can and can't do

You can only do what your TenPinHub account can do. A bowler acts on their own sign ups, scores and bets. An officer acts only in leagues where they're an officer. Organizers and managers act only in the events and leagues they run. Anything that costs money, replaces a score, notes dues or changes who bowls whom is shown to you first and waits for your yes. Four things happen as soon as you ask: sending a score with nothing to check, switching which league it works in, passing on a bet, and taking back a challenge you sent.

Announcements and recaps for your league come back as drafts for you to send yourself. Other bowlers hear from TenPinHub only as they would from the app: a notice of a challenge or bet sent to them, or of where they bowl next. No tool approves scores, changes payouts or acts for another bowler.

## What it runs

The plugin is written instructions and one connection, to https://tenpinhub.ai/api/mcp, which you sign in to yourself. It has no scripts, hooks or packages. It doesn't install anything else, change settings, or create scheduled tasks. No information goes from the plugin to any other service.

## What TenPinHub keeps

Nothing you write is sent to TenPinHub for product improvement, analytics, marketing or model training unless you choose to share it. This plugin's skills never send feedback or offer to. The TenPinHub connection can send something to TenPinHub's fix list only if you ask for that yourself, and it's off by default.

To do the job, TenPinHub keeps what you do through it the same as in the app: your sign ups, scores, bets and the dues an officer notes. When an organizer or manager places bowlers by hand, the event keeps one short line saying what to change, who did it, when, and who was where before and after, so it can be undone. TenPinHub keeps which AI app you connected, when, and when it was last used, not what you typed.

## License

The files in this plugin are under the MIT License, in `LICENSE`. TenPinHub itself is a separate service with its own terms at https://tenpinhub.ai/terms.
