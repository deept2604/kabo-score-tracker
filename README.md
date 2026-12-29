# Kabo score tracker

A one-page score tracker for the card game Kabo. After each round, tap who called Kabo and who was lowest. It adds the points and keeps a leaderboard.

<img src="screenshot.png" alt="The score tracker on a phone: a leaderboard on top, then a card for each player with two buttons, Called Kabo and Lowest" width="300">

## Other names for the game

Kabo is also spelled Cabo, and the same family of games goes by Cambio, Pablo, Cactus and Dacz ([Pagat](https://www.pagat.com/draw/golf.html) covers them as Golf with power cards). Rules differ from table to table, so check the card below against yours.

## How to use it

1. Open [deeptalreja.me/kabo-score-tracker](https://deeptalreja.me/kabo-score-tracker/), or download `index.html` and open it in a browser.
2. Add at least two players and press **Start playing**.
3. After each round, tap **Called Kabo** for the player who called and **Lowest** for whoever had the lowest hand. If players tie, tap all of them.
4. Check the points shown above the button, then press **Save round**.

Made a mistake? **Fix** changes any round, and **Undo** removes the last one. You can add or remove players in the middle of a game, and earlier games stay on the page.

## Moving to another phone or laptop

Phone about to die? Press **Move to another device**, then scan the QR code with the other phone, or send yourself the link. The other device shows the game and asks before it opens it.

- The link holds the whole game, so there is no account and nothing is uploaded. Anyone with the link can see the names and scores in it.
- It is a copy from that moment. Rounds saved afterwards need a new link, so make it before the battery runs out.
- If the other device already has the game, it shows how many rounds each copy has and lets you choose. Nothing is replaced without asking.
- This works from the web address, not from a downloaded file.

## The rules on one card

<img src="rules.png" alt="Kabo rules card: how to start, the three choices on a turn, what 7 to Queen do when drawn and thrown, what each card is worth, and the round score" width="400">

## Points

| What happened | Points |
|---|---|
| You called Kabo and were lowest on your own | +2 |
| You called Kabo and someone else was lower, or tied with you for lowest | −2 |
| You did not call and were lowest, tied or not | +1 |
| Everyone else | 0 |

The highest total leads. If your table plays by other numbers, change the `pts` function in `index.html`. It is the only place the scoring rule lives.

## Where scores are kept

Scores stay in the browser you use, on that device. There is no account and no shared copy, so a second phone will not see them unless you move the game to it, and clearing the browser's data erases them.

It is one HTML file with no build step. The only thing it loads from the internet is a font, and it works without it.
