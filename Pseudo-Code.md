Note: The new StatKeeper System will reuse the swipe.js object and responsive.js object, but they will be reviewd.

**Starting to load page**
* Start Screen Setup
  1. Measure the Screen and put values in variables screen_x and screen_y
  2. Subtract 10 from the width and height px count because we will have a 5px border.
  3. get the remaining px and divide by 16.  We will work with 16 colums.  Player name will consume 3 columns and each stat will consume one column. For example, if we have 727 horizontal pixels, (727-10) / 16 = 45.4375.  That number is then multiplied by the column number. First, the name column would be round(45.4375*3,0) or 146.3125 or 146. therefore we would draw a vertical line at 146 + 5px border = 151.  The next column active range starts at 152 and extends to round(45.4375 * 4,0) = 181.75 so 182. Draw the vertical line at 183, column three strike zone starts at 184 and so on.
  4. Columns are as follows. (Name:3, TO, 2made, 2missed,3made, 3missed, FTmade, FTmissed, DReb, OReb, Assist, Steal, Block, Foul.  
  5. Determine the top of the stat zone based on the size of the court. Row size = (Height in Px - header area) / player count > 60 ? 60 : (Height in Px - header area) / player count



