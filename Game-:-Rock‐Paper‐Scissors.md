⸻

🎮 Game Concept: Rock-Paper-Scissors with Joker Twist 

A two-player online card game inspired by Rock-Paper-Scissors, enhanced with limited Joker mechanics for strategy and balance.

⸻

🃏 Deck Composition
	•	3 Rock cards
	•	3 Paper cards
	•	3 Scissors cards
	•	2 Joker cards
	•	Total: 11 cards

⸻

⚔️ Gameplay Flow
	1.	Initial Deal:
	•	Server shuffles all 11 cards.
	•	Each player is dealt 3 random cards.
	•	Remaining cards stay in the deck (not visible).
	2.	Round Play:
	•	Each player selects 1 card.
	•	If a Joker is selected, the player must declare its function (Wild / Reset) before reveal.
	•	Both players reveal cards simultaneously.
	•	Round outcome:
	•	Rock > Scissors
	•	Scissors > Paper
	•	Paper > Rock
	•	Same = Draw
	3.	Joker Rules:
	•	Wild Joker: Acts as Rock, Paper, or Scissors (chosen before reveal).
	•	Reset Joker: Both players discard all remaining cards → dealer reshuffles the full deck → redeals 3 cards each.
	•	Each player may only use Reset once per game.
	•	Double Joker Clash: If both players play a Joker in the same round →
	•	Both receive 1 free point.
	•	Joker’s special ability is ignored.
	4.	Winning Condition:
	•	First player to reach 3 points wins.

⸻

🔧 Technical Notes for Web Application

Frontend (Client-Side)
	•	Framework: React (recommended for real-time UI).
	•	UI Features:
	•	Hand display (3 cards).
	•	Joker decision prompt (Wild → choose Rock/Paper/Scissors OR Reset).
	•	Reveal animation (flip + outcome highlight).
	•	Scoreboard (first to 3).

Backend (Server-Side)
	•	Core Logic Updates:
	•	Deck initialized with 11 cards.
	•	Joker handling:
	•	Track Joker usage per player → enforce 1 Reset max.
	•	Handle double Joker case → award free points, skip abilities.
	•	Require players to submit Joker declaration along with card play.
	•	Score check after each round.
	•	State Tracking:
	•	Player hands
	•	Cards left in deck
	•	Joker usage flags (boolean per player)
	•	Player scores
	•	Communication: WebSockets (e.g., Socket.IO) for instant moves/results.

Database (Optional)
	•	Store player profiles, win history, and leaderboard.
	•	Track stats like Joker usage rate for balance testing.

⸻

🌟 Key Features (Balanced Edition)
	•	Strategic Jokers – limited supply (2 total), forcing careful decisions.
	•	Double Joker Bonus Rule – prevents deadlocks while rewarding bold plays.
	•	One Reset Limit – stops infinite resets and keeps gameplay quick.
	•	Quick Matches – fast-paced best-of-3 scoring system.

⸻