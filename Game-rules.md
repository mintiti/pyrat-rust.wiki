:construction: UNDER CONSTRUCTION :construction: 

# Core game mechanics
## 1. The maze

1. **Definition**: The PyRat field is a rectangular grid of cells, arranged in height × width dimensions.
2. **Walls**:  
    * Some pairs of adjacent cells are divided by walls.  
    * A wall prevents any movement between those cells.  
    * Regardless of where walls are placed, every cell in the maze is connected to every other cell by some valid path.  

3. **Mud**:  
    * Mud is a terrain feature located between certain pairs of adjacent cells where there is no wall.
    * Traversing a mud passage requires multiple turns. A player commits to moving through mud on turn one, remains in the starting cell for the necessary delay, and finally appears in the destination cell once the delay is complete.
    * The specific length of this delay depends on the mud’s value (e.g., a mud value of N means the player arrives on the Nth turn after issuing the move).

## 2. Cheeses

1. **Placement**: Pieces of cheese are placed in certain cells at the start of the game. Their positions may be determined by random or symmetrical distribution, but these details do not affect the fundamental rules.
2. **Collection**: Whenever a player enters a cell containing cheese, that cheese is collected and removed from the maze. The scoring effect of collecting cheese is described in the scoring rules.
3. **Simultaneous collection**: If both players arrive in a cheese-containing cell on the same turn, they split the reward.

## 3. The players

1. **Rat** and **Python** are the two opposing players.
2. **Starting positions**: By default, Rat begins in the top-right cell of the grid, while Python begins in the bottom-left cell. (Alternate configurations may place them in different starting cells, as long as they both have distinct positions.)
3. **Ghostly movement**: Neither player blocks the other. Players can cross paths or occupy the same cell simultaneously.

## 4. Actions and movement

1. **Basic moves**:
    - A player may attempt one of five actions each turn: Move Up, Move Down, Move Left, Move Right, or Stay.
    - A move into a wall or out of bounds is treated as Stay.
2. **Mud delays**:
    - If a player chooses a move that passes through mud, it will not be completed until after the specified delay.
    - During the delay, the player’s other actions are ignored.
    - A player cannot collect cheese while still in transit.

### Movement during mud transit
- When a player initiates movement into mud with delay **N**
  - The player is locked into the direction for **N** turns.
  - On turn 1: The movement starts; the player's position remains the starting cell.
  - On turn **N**: The movement completes; the player's position updates to the destination cell.
- During transit:
        All actions are ignored.
        Cheese in the destination cell cannot be collected until turn **N**.
    If another mud movement is queued during transit, it is ignored.

## 5. Scoring and winning

1. Cheese points:
    - Collecting a piece of cheese normally grants one point.
    - If both players collect a cheese simultaneously, each earns half a point.
2. Endgame conditions (details to be elaborated):
    - Once all cheese is collected or a certain number of turns has passed, the game concludes.
    - The player with the higher score is declared the winner.
    - If scores are tied under the final condition, the game is a draw.

## 6. Default tournament game configuration

:construction: UNDER CONSTRUCTION :construction: 

## 7. Possible game variants 


:construction: UNDER CONSTRUCTION :construction: 