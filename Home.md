# Overview

The Fast-Dealing Game of Inequality 

## Value Props
- high quality art with a MoMA pedigree
- sites as DAOs or "markets"
- R&D 
     - Settlement/Tokenization (Avalanche) <> Verifiable Game State (ZK Rollups, validity of verified msg tree)
     - Existing gaming SDKs/partnerships
     - AvaLabs dApp Team

### Game
If uneven growth is the rule, winning is within our reach

**Need to figure out optimal payouts.**

#### Users can win at two levels

##### 1. Game Instance
- max gain: `price(deck)`
- coll win: `price(buyIn - delta)`
- max loss: `price(buyIn)`

##### 2. ROI from house
- Pay into a product pool "Symtactics Lobby"
- ROI in Uneven Growth
   - payouts via fractional shares
   - Milestones are the mechanism vs sites.
   - bet against players(?)

#### Uneven Growth Milestones
- Based on chance
- "debt" to external actor 
    - in a secondary market, you can invest in this to bet against players
    - at the product level, this is the house (Symtactics lobby)
- at the theme level, this is creditors (MNCs, China::Hong Kong) 

Individual Win
Collective Win
Universal Defeat

### Players
**Competition**
- win money from sites (?) _**TODO: payout**_
- win money from house
- if you win, you win big.

**Coordination**
- Collective Win is a defense against an Individual Win
- Collective Win is a hedge from losing it all (Universal Defeat)
  - collusion is fun
  - if someone goes bankrupt, they could partner with another player
  - ensure that all players don't collude to profit-share from an Individual Win

### Space
Generalizable. Currently a hex grid, but it's really about distance and sets. 

### Assets
- Zero sum
- Fixed Cap (64 resources, 12 items)
- Deflationary - rewards from developing sites result in scarcity
- Scarcity results in fights.

1. Resources are fungible
- Like currencies
- Market wilds toggle fungibility
- value derives from sites and market wilds

2. Items are NFTs
- unique names
- relevant to area  
- steganographic AR - items could toggle ability to see invisible events
- randomize 

### Chance

- Events - Bad luck that results in payouts to Uneven Growth Milestones
- 
Intervene/Develop/Drain

## Implementation

1. UI
    - multiplayer
    - rendering engine
    - steganographic AR 
        - items that toggle cools effects. NFT items could toggle abilities (see invisible events, other players' hands).  
        - Dan Taeyoung/Farzin(?)
2. Game state
    - SGX (?)
    - how to validate terminal winning condition
    - what if you took turns signing moves. you publish the “longest" chain at the move. 
    - use integrity proof to prove game is in a legal state (good example of this that tyler will find: uses chessboard state)
        - applies a series move of moves
        - you can supply chess board and it validates the moves
    - Players pass around state
    - verify latest move in valid then i move.
    - collusion - fraudulent move
    - make move, sign it, and you make a winning move, you need to be able to publish that right away
    - ZK Rollups (Cairo/Starknet)
    - writing messages and passing game state around then publishing for payout settlements
    - how to guard against censorship
    - should be able to recover game state from this layer
3. Settlement 
    - Avalanche
    - Theme Kits
        - pays out royalties 

**Hexes** 
Currently arrayed in a hexagonal grid.
- [Redblob Hexagons](https://www.redblobgames.com/grids/hexagons/)
- [Redblob Implementation](https://www.redblobgames.com/grids/hexagons/implementation.html)
- [Hex Grid Geometry for Game Developers](http://www.gamelogic.co.za/downloads/HexMath2.pdf)
- [Observable demo](https://observablehq.com/@rudifa/hexagonal-game-board-with-hex-grid-cells)

## implementation ideas
- NFTs as fundraisers?

## presentation

> what should we include

- timeline
- budget?
- existing gaming SDKS that we can leverage and/or expand upon
- demonstrate a thoughtful approach to how a game can run on a blockchain: game state (partly on-chain), settlement of money (similar to poker lobby)
- how this ties into the current 'frontiers' in blockchain (i.e. L1 scaling: on-chain data, new chains (AVA, SOL, etc) and vertical scaling (zero-knowledge roll ups, metadata anchored into L1 state)
- Gavin's NFT that he imports into the game
- NFT lifecycles - exists for the instance of the game, or across game

- v1 = get together and play this game
- v2 = historic performance, future games that have value from previous games. 


## next steps
- create more documentations and flesh out presentation outline: how do we pitch, what is the value prop (momo & jochen)
- gather assets, visuals, process docs to potentially use (jochen)
- figure out timeline
- figure out budget: how much is it worth to AVA for us to build this thing for them
- figure out contract: do we need to put something in writing in terms of the IP of the game



## meetings

- presentation on Oct 8 meeting


### New IDEAs
- War Games movie aesthetic - cool wargame animations as loading icons to deal with slow blockchains
- seasons of symtactics: depending on performance game gets harder/more expensive, whatever
   - treaasury
      - seasonal weather aspect - stock market - game might be more difficult but buy-in is higher.
      - $20 goes $10 to buy-in. $10 goes into other pool

### THEMES
- chugy - scented candles, love, pray, joe biden, "how do you open a PDF?"

