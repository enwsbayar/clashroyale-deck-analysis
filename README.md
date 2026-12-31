# Clash Royale Deck Analysis

Which cards win? I took 59,628 leaderboard players, collected 115,874 winning decks and counted.

<p align="center">
  <img src="docs/top-cards.png" alt="Top 10 most frequent cards in winning decks: Barbarian Barrel, Skeletons, Furnace, The Log, Minions, Zap, Arrows, Goblin Curse, Fireball, Poison" width="820">
</p>

- **Cheap cards are everywhere.** Skeletons and The Log are near the top, and they are also the most common pair, seen together 15,490 times.
- **A winning deck costs 3.55 elixir** on average.
- Barbarian Barrel is the most used card. It appears 20,992 times.

<p align="center">
  <img src="docs/card-pairs.png" alt="Top 10 card pairs in winning decks" width="820">
</p>

| Average cost of a deck | Cost and rarity of the cards |
|:---:|:---:|
| <img src="docs/elixir.png" alt="Histogram of average elixir cost per winning deck"> | <img src="docs/heatmap.png" alt="Heatmap of elixir cost against card rarity"> |

The notebook also has the rarity split, the ten least used cards and the ten most successful decks.

These are the decks that won, not all decks, and a player who won five times with the same deck counts five times. A card can be high here because it is strong or because everybody plays it. The numbers are a snapshot from the day the data was collected.

## Run it

```bash
git clone https://github.com/enwsbayar/clashroyale-deck-analysis.git
cd clashroyale-deck-analysis
pip install pandas matplotlib requests jupyter
jupyter notebook cr_card_popularity_meta.ipynb
```

The data is in the repo, so the notebook runs as it is.

```
data/winner_decks.txt   the decks
data/winner_cards.txt   the cards in them
data/players.txt        the players they came from
helpers/                scripts that collected the data from the Clash Royale API
```

MIT License. This is a fan project, not affiliated with Supercell.
