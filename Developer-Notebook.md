# Paper Prototype Development
The submission for Sprint 2 of the 2026 Climate Jam requires a playable paper prototype. Here's the research the prototype was based on.
## Main Play Board
* Dimensions of lot (based on measurements of a typical midtown parcel from [PimaMaps](https://www.pima.gov/1949/PimaMaps): 70 ft x 120 ft = 8400 sq ft
* Dimensions of usable back yard space (area not occupied by the house or patio): 35 ft x 70 ft = 2450 sq ft
* Dimensions of usable front yard space (area not occupied by driveway or walkway to the entrance): 20 ft x 40 ft = 800 sq ft

### Garden Area
These dimensions were used to create the garden area on the main board. To avoid a lot of dead space on the board for the house, driveway, sidewalk, etc., the game board only shows the space for a backyard garden - which is the most likely location for a garden. While Tucson City Code has been revised to allow a front yard garden, in most cases it is impractical.

The dimensions of the garden area on the paper prototype play board are 3.5" x 7".

The background color for the garden area came from using the eyedropper tool on a photo of bare ground at the Arcadia Sky Community School in Central Tucson. The hex code for the color is f2d4b9.

### Planting Beds
A common stock tank size for raised bed gardens and a recommended size for a planting bed are both 3' wide by 8' long. At the scale of the play board, this makes the planting beds 0.3" x 0.8". A minimal walkway border between the planting beds would be 2'. This isn't very big, but it would maximize planting area. Placing the planting beds on the garden area resulted in a 7x7 matrix of planting beds. 

The color for the beds was selected with the eye dropper from planting beds at the Keeling Neighborhood Garden north of Downtown Tucson. The hex code for the color is 715f54 with the edge of the planting bed having a code of c4a390.

_Update: Having 49 planting beds on a game board was too unwieldy. The board layout was changed to five planters that are the size of mini playing cards, with yield boxes above the planter to collect yield tokens (which are converted to harvest tokens if the plant in the planting bed survives to harvest)._

### Turn Indicator
Turns in the game are one month in duration and are based on the Tohono O'odham planting calendar.

### Monthly Yield
A D6 is rolled by each player every turn to indicate the amount of rainfall for the month (based on historical averages) and the yield for the month is read off of the crop card and added to the yield box. Yields are based on the water needs for the specific plants at that phase in their growing cycle.

# Sonoran Gardener: The Card Game
While I may return to the board game at a later date, as it opens the possibility of deeper play and exploring more nuances of desert gardening (as well as lending itself more readily to development as a computer game), I have decided to simplify to a card game as a quick and easy entry to the concepts. This is the initial design concept.

## Objective
To have the most harvested _crop_ cards at the end of twelve turns (three years of four seasons each)

## Components
* 72 _crop_ cards per player
  * Each _crop_ card has the name of a crop, a planting season, a harvest season, and the water needs (low, medium, or high)
  * The mix of water needs is expected to be 48 low, 18 medium, and 6 high water use crops
* 20 _utility water_ cards per player
  * If the player doesn't have a rainwater card in a planting plot, they must play a _utility water_ card (which may also be needed in response to an event)
  * Once a crop is harvested or dies, the associated _utility water_ card is discarded and can not be used again
* 5 _rainwater_ cards per player
  * A player can use one card per season in lieu of planting one planting plot
  * Once played, the rainwater card remains on the table
* 12 _calendar_ cards
  * Three years of four seasons each
* 36 _event_ cards
  * Most event cards are negative or neutral in their effects; for example
    * _drought_ events will kill any crops with medium or high water use, unless a _utility water_ card is played on each medium water use crop or two utility water cards are played on each high water use crop
    * _storm_ events will kill fragile crops that stand up, like corn
    * _flooding_ events will kill crops that are not tolerant of excess water
  * For this initial prototype, the balance will be 18 negative and 18 neutral _event_ cards
    * With a very lucky shuffle, a game could have no negative events
    * With a very unlucky shuffle, there could be a negative event every season
    * _event_ cards effect all players in the game

## Turn Sequence
1. Flip the top card of the _calendar_ deck
2. Harvest _crop_ cards that have reached their harvest season and place them in the player's harvest pile
3. Plant water in up to five planting plots (either skip planting one plot to place a _rainwater_ card or play _utility water_ cards in each plot to be planted)
4. Plant _crop_ cards in planting plots with a water card (except a plot with a _rainwater_ card that was just played). The planting season on the _crop_ card must match the planting season on the upturned _calendar_ card
5. A player may discard one _crop_ card from their hand to their _crop_ deck discard pile
6. Flip the top card of the _event_ deck and follow the directions
7. Players draw cards from the _crop_ deck to bring their hand back up to seven cards
8. Return to step 1, unless this was the final season of the game

## End Game
After the final season, players add up the number of cards in their harvest pile. The highest number of cards wins!