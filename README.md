# 3-Card Poker Bot

**A smart poker bot that uses math to win.**

This is the code for a poker bot built for a coding competition. Instead of guessing or using basic rules like "always bet if I have a pair," this bot calculates the exact mathematical best move for every turn.

## How It Works: The "Bucket" Strategy

Most beginners write bots that just look at their own cards. Our bot is smarter—it looks at the **opponent's** cards too.

### 1. It Counts Every Card

The bot doesn't guess. Because a 3-card poker deck is small, the bot can check **all 1,176 possible hands** the opponent might have. It calculates exactly how many of those hands we can beat.

### 2. Reading the Opponent ("Buckets")

We assume the opponent plays logically:

* **"Raise Bucket":** They bet big with their best cards.
* **"Call Bucket":** They match bets with okay cards.
* **"Fold Bucket":** They quit with bad cards.

If the opponent raises, our bot only compares our hand against their "Raise Bucket" (their best cards). We don't waste money betting against weak hands they would have folded anyway.

### 3. Making the Decision (Expected Value)

For every turn, the bot calculates a "score" for each move:

* **Call:** How many points do we win on average?
* **Raise:** Is it worth the risk to bet more?
* **Fold:** Is it better to just lose 1 point now?

It picks the move with the highest score.

### 4. Being Tricky

* **Bluffing:** 5% of the time, the bot bets with bad cards just to confuse the opponent.
* **Attacking:** If the opponent plays too scared (folds too much), our bot bluffs more often to steal their points.

## Files in this Project

* `my_bot.py` - **The Bot.** This is the main code that plays the game.

## How to Run It

### Prerequisites

* You need Python installed.

### 1. Play a Match

Run this command to make our bot play against the Dummy bot:

```bash
python master_persistent.py player_template.py dummy.py

```

### 2. Reset the Score

To start a new game from zero:

```bash
python master_persistent.py player_template.py dummy.py --reset

```

## Results

It traps bad players when they bet too much and bullies players who fold too much.


