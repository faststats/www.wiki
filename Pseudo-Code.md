Note: The new StatKeeper System will reuse the swipe.js object and responsive.js object, but they will be reviewd.
**Get Event Specifics**
* Load variables
  1. Column boundaries will be held in variables C1, C2, C3...C16.  Values will be supplied below once the page is loaded and we know the screen size.
  2. Other variables event_id, event_dt, venue, team_id, team_name, opp_id, opp_name
  3. Need array for players with key of id from players table.
    * call stored procedure to get a result set of players from event_players containing id, short_name, uniform for only the home players in the game.
    * assign row zero of array to opponent player id. (all opponent team and player ids are > 10000
    * loop through and create an array with key of 1 -> count(players)
    * these array keys will match the row number for the player.
**Get Screen Parameters**
* Start Screen Setup
  Note: there will be a header area, but not a header iframe. It will likely contain buttons along with the scoreboard.
  1. Measure the Screen and put values in variables screen_x and screen_y
  2. Subtract 10 from the width and height px count because we will have a 5px border.
  3. get the remaining px and divide by 16.  We will work with 16 colums.  Player name will consume 3 columns and each stat will consume one column. For example, if we have 727 horizontal pixels, (727-10) / 16 = 45.4375.  That number is then multiplied by the column number. First, the name column would be round(45.4375*3,0) or 146.3125 or 146. therefore we would draw a vertical line at 146 + 5px border = 151.  The next column active range starts at 152 and extends to round(45.4375 * 4,0) = 181.75 so 182. Draw the vertical line at 183, column three strike zone starts at 184 and so on.
  4. Columns are as follows. (Name:3, TO, 2made, 2missed,3made, 3missed, FTmade, FTmissed, DReb, OReb, Assist, Steal, Block, Foul.  
  5. Determine the top of the stat zone based on the size of the court. Row size = (Height in Px - header area) / player count > 60 ? 60 : (Height in Px - header area) / player count
=======
Now we know the size of both the columns and rows. we will use images that contain from 10 to 15 rows for stats plus a header row.  They will stretch to fit the available screen space.



