# UNO in Python

A terminal UNO engine written in object-oriented Python, meant to grow into a multiplayer game.

> **Work in progress.** Dealing, turn selection and move validation work. Playing a card and card effects are not implemented yet, so a full game cannot be played.

## Run it

Python 3.10 or later, no dependencies.

```bash
python3 main.py
```

It shuffles the deck, deals 7 cards to two players, picks who starts, shows which cards are playable and asks for a card number.

## Done

- Card hierarchy: number, skip, reverse, +2, wild and wild +4
- Deck: generation, shuffle, draw
- Players, hands and game configuration (2 to 4 players)
- Rules: which card can be played on which
- Explicit exceptions for invalid moves and invalid game states

## To do

- [ ] Play the chosen card and move on to the next player
- [ ] Effects of the special cards
- [ ] End of the game
- [ ] Tests
- [ ] Multiplayer server over WebSocket, in Docker

## Structure

```
main.py          starts a two-player game
engine/          game logic
  Cards/         one class per type of card
  GameEngine.py  game setup and turns
  rules.py       move validation
  deck.py, hand.py, Player.py, GameConfig.py
cli/             terminal display (empty for now)
```
